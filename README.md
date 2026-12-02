package com.yce.service;

import com.github.pagehelper.PageHelper;
import com.github.pagehelper.PageInfo;
import com.yce.constant.Constant;
import com.yce.constant.MessageCode;
import com.yce.daoMapper.InfantAnbunMapper;
import com.yce.daoMapper.InfantFumeiAreaMapper;
import com.yce.daoMapper.InfantSummary_2_Mapper;
import com.yce.dto.CommonException;
import com.yce.dto.CommonRequestBaseDto;
import com.yce.dto.CommonResponse;
import com.yce.dto.UserInfoToken;
import com.yce.dto.infant.InfantSummary_2_DetailDto;
import com.yce.entities.InfantAnbunSettingInfoEntity;
import com.yce.entities.InfantS1Entity;
import com.yce.entities.InfantS2Entity;
import com.yce.service.common.CommonResponseFactory;
import com.yce.utils.EmptyUtil;
import com.yce.utils.FileEditUtil;
import com.yce.utils.PoiExcelUtil;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;
import org.apache.poi.ss.usermodel.Sheet;
import org.apache.poi.ss.usermodel.Workbook;
import org.apache.poi.ss.usermodel.WorkbookFactory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.config.ConfigurableBeanFactory;
import org.springframework.context.annotation.Scope;
import org.springframework.core.io.ClassPathResource;
import org.springframework.core.io.Resource;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.io.FileOutputStream;
import java.io.IOException;
import java.io.InputStream;
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;

/**
 * 幼児2次集計（特調校按分）
 */
@Service
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
@Slf4j
@Transactional(rollbackFor=Throwable.class)
public class InfantSummary_2_Service {

    @Autowired
    private CommonResponseFactory commonResponseFactory;

    @Autowired
    private InfantFumeiAreaMapper sqlFumei;

    @Autowired
    private InfantSummary_2_Mapper sqlS2;

    @Autowired
    private InfantAnbunMapper sqlAnbun;

    // 学校区分
    private final String SCHOOL_KBN_ELEM = "1"; // 学校区分：小学校

    //エクセル出力用固定データ
    private final String PRINT_TEMPLATE_FILE_NM = "excel/2次集計結果テンプレートファイル.xlsx";
    private final String PRINT_OUTPUT_FILE_NM = "2次集計結果情報.xlsx";
    private final String SAVE_DIR = "infantSummary2";
    private final String PRINT_TMP_DIR =  "/excel/output";
    private final String PRINT_SHITEI_KOU = "指定校";
    private final String PRINT_INFANT_COUNT = "幼児数";
    private final String PRINT_UKEIRE_KOU_1 = "受入校①";
    private final String PRINT_UKEIRE_KOU_2 = "受入校②";
    private final String PRINT_INFANT_ANBUN_COUNT = "按分人数";
    private final String PRINT_AFTER_ANBUN_SHITEIKOU_INFANT_COUNT = "按分後指定校人数";

    /**
     * 2次集計処理実行情報
     * 2次集計の実行情報（集計実行日・集計実行者）と、集計実行で保存した2次集計結果リストを返す
     * ※2次集計が未実行の場合は、info:nullを返す
     * @param reqDto
     * @return
     * @throws Throwable
     */
    public CommonResponse selectOne_S2_ExecuteInfo(CommonRequestBaseDto reqDto) throws Throwable{

        // 入力チェック
        if( reqDto.getYear() == null || reqDto.getYear() < Constant.targetMinYear ){
            return this.commonResponseFactory.createAddMsg(MessageCode.VALIDATION_FAIL, "年度は" + Constant.targetMinYear + "以上を指定してください");
        }

        InfantS2Entity et = this.sqlS2.selectOne_S2_ExecuteInfo(reqDto.getYear());

        if(et == null){
            // 実行情報無しなら、info:nullを返してあげる（FEに託す※メッセージ内容は画面では利用しないけど記録用としてレスポンス）
            return this.commonResponseFactory.warn(MessageCode.W_NOT_EXEC_SYUKEI_S2);
        }

        // ページネーション（page_sizeが未指定/0以下の場合は全件取得）
        Integer reqPageSize = reqDto.getPage_size();
        boolean isPaging = reqPageSize != null && reqPageSize > 0;
        if( isPaging ){
            // 改ページ設定
            int reqCurrentPage = reqDto.getCurrent_page() == null ? 1 : reqDto.getCurrent_page();
            PageHelper.startPage(reqCurrentPage, reqPageSize);
        }

        // 2次集計結果（集計実行時に保存したもの）
        List<InfantSummary_2_DetailDto> s2List = this.sqlS2.selectList_S2_result(reqDto.getYear(), SCHOOL_KBN_ELEM);
        PageInfo<InfantSummary_2_DetailDto> pageInfo = new PageInfo<>(s2List);

        et.setSummary_2_list(s2List);
        et.setPage_size(isPaging ? reqPageSize : 0);
        et.setCurrent_page(pageInfo.getPageNum());
        et.setTotal_size((int) pageInfo.getTotal());

        return this.commonResponseFactory.success(et);

    }

    /**
     * 2次集計 実行
     * 1次集計結果を「指定校：受入校①：受入校②」ごとに集計し、採用按分率で受入校①②へ按分した結果を
     * 集計表2次テーブル（infant_summaries_s2）に登録する（対象年度のデータを洗替）
     * ※1次集計が未実行の場合は登録しない
     * @param reqDto
     * @param uToken
     * @return 更新後の実行情報
     * @throws Throwable
     */
    public CommonResponse execute_S2(CommonRequestBaseDto reqDto, UserInfoToken uToken) throws Throwable{

        Integer reqYear = reqDto.getYear();

        // 入力チェック
        if( reqYear == null || reqYear < Constant.targetMinYear ){
            return this.commonResponseFactory.createAddMsg(MessageCode.VALIDATION_FAIL, "年度は" + Constant.targetMinYear + "以上を指定してください");
        }

        // 2次集計は1次集計結果を元にするため、1次集計が未実行なら処理中断
        InfantS1Entity s1Et = this.sqlFumei.selectOne_S1_ExecuteInfo(reqYear);
        if( s1Et == null ){
            return this.commonResponseFactory.warn(MessageCode.W_NOT_EXEC_SYUKEI_S1);
        }

        // 採用按分率で受入校へ按分するため、按分率登録が未実行なら処理中断
        InfantAnbunSettingInfoEntity anbunEt = this.sqlAnbun.selectOneAnbunSettingInfo(reqYear);
        if( anbunEt == null ){
            return this.commonResponseFactory.warn(MessageCode.W_NOT_EXEC_ANBUN_REGISTER);
        }

        // ========== 集計処理実行  ==========
        List<InfantSummary_2_DetailDto> s2List = this.sqlS2.selectList_S2_calc(reqYear, SCHOOL_KBN_ELEM);

        // 1次集計結果が0件の場合も、集計対象が無いため処理中断
        if( EmptyUtil.isEmpty(s2List) ){
            return this.commonResponseFactory.warn(MessageCode.W_NOT_EXEC_SYUKEI_S1);
        }

        // 受入校への按分人数・按分後の人数を計算
        for( InfantSummary_2_DetailDto dto : s2List ){
            this.calcAnbunCount(dto);
        }

        // 集計表2次テーブルを洗替
        this.sqlS2.deleteSummary_2(reqYear);

        for (int i = 0; i < s2List.size(); i += Constant.BATCH_SIZE) {

            List<InfantSummary_2_DetailDto> batch = s2List.subList(i, Math.min(i + Constant.BATCH_SIZE, s2List.size()));

            //DBデータ作成
            this.sqlS2.insertSummary_2(reqYear, batch);
        }

        // 集計情報更新
        this.sqlS2.updateInsert_S2_ExecuteInfo(reqYear, uToken);

        // レスポンス作成（更新後の実行情報）
        InfantS2Entity infoEt = this.sqlS2.selectOne_S2_ExecuteInfo(reqYear);

        return this.commonResponseFactory.success(infoEt);
    }

    /**
     * 受入校①②への按分人数・按分後の人数を計算して設定
     * 按分人数 = 指定校の人数 × 按分率（受入校①②それぞれ、年齢ごとに小数第1位で四捨五入）
     * 按分後の人数 = 指定校の人数 - 受入校①への按分人数 - 受入校②への按分人数
     * ※按分率が無い（受入なし・受入校②なし・按分率未登録）場合は按分人数0人
     * ※四捨五入により受入校①②の按分人数の合計が指定校の人数を超える場合は、
     *   按分後の人数がマイナスにならないよう、受入校②の按分人数を減らす
     */
    private void calcAnbunCount(InfantSummary_2_DetailDto dto) {

        // 0歳～5歳の人数（配列の添字0=0歳）
        Integer[] shiteiCnts = {
                dto.getShiteikou_count_age_0(), dto.getShiteikou_count_age_1(), dto.getShiteikou_count_age_2(),
                dto.getShiteikou_count_age_3(), dto.getShiteikou_count_age_4(), dto.getShiteikou_count_age_5()
        };

        int[] anbunCnts  = new int[shiteiCnts.length]; // 受入校①への按分人数
        int[] anbun2Cnts = new int[shiteiCnts.length]; // 受入校②への按分人数
        int[] resultCnts = new int[shiteiCnts.length]; // 按分後の人数
        for( int i = 0; i < shiteiCnts.length; i++ ){
            int shiteiCnt = shiteiCnts[i] == null ? 0 : shiteiCnts[i];
            anbunCnts[i]  = this.calcAnbunCountAge(shiteiCnt, dto.getAnbun_rate());
            anbun2Cnts[i] = Math.min(this.calcAnbunCountAge(shiteiCnt, dto.getAnbun2_rate()), shiteiCnt - anbunCnts[i]);
            resultCnts[i] = shiteiCnt - anbunCnts[i] - anbun2Cnts[i];
        }

        dto.setAnbun_count_age_0(anbunCnts[0]);
        dto.setAnbun_count_age_1(anbunCnts[1]);
        dto.setAnbun_count_age_2(anbunCnts[2]);
        dto.setAnbun_count_age_3(anbunCnts[3]);
        dto.setAnbun_count_age_4(anbunCnts[4]);
        dto.setAnbun_count_age_5(anbunCnts[5]);
        dto.setAnbun_count_total(this.sum(anbunCnts));

        dto.setAnbun2_count_age_0(anbun2Cnts[0]);
        dto.setAnbun2_count_age_1(anbun2Cnts[1]);
        dto.setAnbun2_count_age_2(anbun2Cnts[2]);
        dto.setAnbun2_count_age_3(anbun2Cnts[3]);
        dto.setAnbun2_count_age_4(anbun2Cnts[4]);
        dto.setAnbun2_count_age_5(anbun2Cnts[5]);
        dto.setAnbun2_count_total(this.sum(anbun2Cnts));

        dto.setResult_count_age_0(resultCnts[0]);
        dto.setResult_count_age_1(resultCnts[1]);
        dto.setResult_count_age_2(resultCnts[2]);
        dto.setResult_count_age_3(resultCnts[3]);
        dto.setResult_count_age_4(resultCnts[4]);
        dto.setResult_count_age_5(resultCnts[5]);
        dto.setResult_count_total(this.sum(resultCnts));
    }

    /**
     * 1年齢分の按分人数を計算（小数第1位で四捨五入）
     * ※按分率がnullの場合は0人
     */
    private int calcAnbunCountAge(int shiteiCnt, BigDecimal anbunRate) {

        if( anbunRate == null ){
            return 0;
        }

        return BigDecimal.valueOf(shiteiCnt)
                .multiply(anbunRate)
                .setScale(0, RoundingMode.HALF_UP)
                .intValue();
    }

    /**
     * 合計人数
     */
    private int sum(int[] cnts) {
        int total = 0;
        for( int cnt : cnts ){
            total += cnt;
        }
        return total;
    }

    /**
     * 印刷
     * @param reqInfo
     * @param userInfoToken
     * @return
     * @throws IOException
     */
    public CommonResponse printExcel(HttpServletResponse response, CommonRequestBaseDto reqInfo, UserInfoToken userInfoToken) throws Throwable {

        Integer reqPageSize = reqInfo.getPage_size();
        boolean isPaging = reqPageSize != null && reqPageSize > 0;

        if(isPaging ){
            // 改ページ設定
            int reqCurrentPage = reqInfo.getCurrent_page() == null ? 1 : reqInfo.getCurrent_page();
            PageHelper.startPage(reqCurrentPage, reqPageSize);
        }

        // 2次集計結果（集計実行時に保存したもの）
        List<InfantSummary_2_DetailDto> entList = this.sqlS2.selectList_S2_result(reqInfo.getYear(), SCHOOL_KBN_ELEM);

        Resource resource = new ClassPathResource(PRINT_TEMPLATE_FILE_NM);

        String saveDir = FileEditUtil.getSaveDirTmpPath(reqInfo.getYear(), SAVE_DIR);
        String tmpDir = saveDir + PRINT_TMP_DIR;

        String tmpPath = tmpDir + "/"
                + userInfoToken.getUser_id() + "_"
                + System.currentTimeMillis();

        try (InputStream is = resource.getInputStream();
             Workbook wb = WorkbookFactory.create(is)) {

            Sheet sheet1 = wb.getSheetAt(0);

            int COL_START = 0;
            int row = 4;

            for (InfantSummary_2_DetailDto ent : entList) {
                int col = COL_START;
                int groupStartRow = row;
                PoiExcelUtil.setCell(sheet1, row, col++, PRINT_SHITEI_KOU);
                PoiExcelUtil.setCell(sheet1, row, col++, ent.getShiteikou_nm());
                PoiExcelUtil.setCell(sheet1, row, col++, ent.getShiteikou_code());
                PoiExcelUtil.setCell(sheet1, row, col++, ""); //按分前人数のため按分率がnull
                PoiExcelUtil.setCell(sheet1, row, col++, PRINT_INFANT_COUNT);

                // 按分前人数
                PoiExcelUtil.setCell(sheet1, row, col++, ent.getShiteikou_count_age_0());
                PoiExcelUtil.setCell(sheet1, row, col++, ent.getShiteikou_count_age_1());
                PoiExcelUtil.setCell(sheet1, row, col++, ent.getShiteikou_count_age_2());
                PoiExcelUtil.setCell(sheet1, row, col++, ent.getShiteikou_count_age_3());
                PoiExcelUtil.setCell(sheet1, row, col++, ent.getShiteikou_count_age_4());
                PoiExcelUtil.setCell(sheet1, row, col++, ent.getShiteikou_count_age_5());
                PoiExcelUtil.setCellWithRightBorder(sheet1, row, col++, ent.getShiteikou_count_total());

                if (!EmptyUtil.isEmpty(ent.getUkeirekou_code())){
                    row++;
                    col = COL_START;
                    PoiExcelUtil.setCell(sheet1, row, col++, PRINT_UKEIRE_KOU_1);
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getUkeirekou_nm());
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getUkeirekou_code());
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getAnbun_rate());
                    PoiExcelUtil.setCell(sheet1, row, col++, PRINT_INFANT_ANBUN_COUNT);

                    // 按分前人数
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getAnbun_count_age_0());
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getAnbun_count_age_1());
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getAnbun_count_age_2());
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getAnbun_count_age_3());
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getAnbun_count_age_4());
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getAnbun_count_age_5());
                    PoiExcelUtil.setCellWithRightBorder(sheet1, row, col++, ent.getAnbun_count_total());
                }

                if (!EmptyUtil.isEmpty(ent.getUkeirekou2_code())){
                    row++;
                    col = COL_START;
                    PoiExcelUtil.setCell(sheet1, row, col++, PRINT_UKEIRE_KOU_2);
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getUkeirekou2_nm());
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getUkeirekou2_code());
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getAnbun2_rate());
                    PoiExcelUtil.setCell(sheet1, row, col++, PRINT_INFANT_ANBUN_COUNT);

                    // 按分前人数
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getAnbun2_count_age_0());
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getAnbun2_count_age_1());
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getAnbun2_count_age_2());
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getAnbun2_count_age_3());
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getAnbun2_count_age_4());
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getAnbun2_count_age_5());
                    PoiExcelUtil.setCellWithRightBorder(sheet1, row, col++, ent.getAnbun2_count_total());
                }

                if (!EmptyUtil.isEmpty(ent.getUkeirekou_code()) || !EmptyUtil.isEmpty(ent.getUkeirekou2_code())){
                    row++;
                    col = 4;
                    PoiExcelUtil.setCell(sheet1, row, col++, PRINT_AFTER_ANBUN_SHITEIKOU_INFANT_COUNT);

                    // 按分前人数
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getResult_count_age_0());
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getResult_count_age_1());
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getResult_count_age_2());
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getResult_count_age_3());
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getResult_count_age_4());
                    PoiExcelUtil.setCell(sheet1, row, col++, ent.getResult_count_age_5());
                    PoiExcelUtil.setCellWithRightBorder(sheet1, row, col++, ent.getResult_count_total());
                }

                // グループ内の最終行だけに下罫線を付ける
                PoiExcelUtil.setCellBottomBorder(
                        sheet1,
                        groupStartRow,
                        row,
                        COL_START,
                        COL_START + (col-1));

                row++;
            }

            //出力先なければ作ります
            FileEditUtil.createFolders(tmpDir);

            //---- Excelファイルに出力する ---
            try (FileOutputStream os = new FileOutputStream(tmpPath)) {
                PoiExcelUtil.setWorkbookPropertyYceStandard(wb);
                wb.write(os);
            } catch (Exception e) {
                e.printStackTrace();
                throw new CommonException(commonResponseFactory.create(MessageCode.E_FAIL_EXCEL_CREATE));
            }

        } catch (Exception e) {
            e.printStackTrace();
            throw new CommonException(commonResponseFactory.create(MessageCode.E_FAIL_EXCEL_CREATE));
        }

        if (!FileEditUtil.isFile(tmpPath) || !resource.exists()) {
            throw new CommonException(commonResponseFactory.create(MessageCode.NO_DOWNLOAD_FILE));
        }

        // 生成したエクセルファイルをダウンロード
        try {

            FileEditUtil.downloadFileInputStream(response, tmpPath, PRINT_OUTPUT_FILE_NM);

        } finally {
            FileEditUtil.deleteFile(tmpPath);
        }

        return commonResponseFactory.success();
    }
}



<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN" "http://mybatis.org/dtd/mybatis-3-mapper.dtd">

<mapper namespace="com.yce.daoMapper.InfantSummary_2_Mapper">

    <!--
        2次集計 集計用リスト（集計実行時に使用。結果は infant_summaries_s2 へ保存する）
        1次集計結果（infant_summaries_s1）を「指定校：受入校①：受入校②」ごとに集計し、受入校①②への採用按分率を取得する
        ・特調区域（tokucho_kbn = '1'）の住所は「指定校(shiteikou_code_1)：受入校①(tokucho_kou_code_1)：受入校②(tokucho_kou_code_2)」で1行に集約する
          ※受入校が1校の区域は、受入校②をnullとする（受入校①が同じでも、受入校が2校の区域とは別の行になる）
        ・特調区域でない住所は、受入校①②をnullとして「指定校：（受入なし）」で1行に集約する
        ・たすき掛け（A校→B校、B校→A校）の場合は、それぞれ別の行になる
        ・学校名、教育委員会コード（PRE）は学校マスタから取得し、PREを元に学校別按分率設定（対象年度）の採用按分率を取得する
        ※按分人数・按分後人数はService側で計算する
        ■テーブル別名
          r ：infant_summaries_s1（1次集計結果）
          t ：上記の集計結果
          s1：学校マスタ（指定校）、s2：学校マスタ（受入校①）、s3：学校マスタ（受入校②）
          a ：学校別按分率設定（対象年度の採用按分率）
    -->
    <select id="selectList_S2_calc" resultType="com.yce.dto.infant.InfantSummary_2_DetailDto">
        SELECT
             t.shiteikou_code
            ,s1.school_nm AS shiteikou_nm
            ,t.ukeirekou_code
            ,s2.school_nm AS ukeirekou_nm
            ,t.ukeirekou2_code
            ,s3.school_nm AS ukeirekou2_nm
            ,t.shiteikou_count_age_0
            ,t.shiteikou_count_age_1
            ,t.shiteikou_count_age_2
            ,t.shiteikou_count_age_3
            ,t.shiteikou_count_age_4
            ,t.shiteikou_count_age_5
            ,t.shiteikou_count_age_0 + t.shiteikou_count_age_1 + t.shiteikou_count_age_2
                + t.shiteikou_count_age_3 + t.shiteikou_count_age_4 + t.shiteikou_count_age_5 AS shiteikou_count_total
            ,a.anbun_rate
            ,a.anbun2_rate
        FROM (
            /* 指定校：受入校①：受入校② ごとの年齢別幼児数 */
            SELECT
                 r.year
                ,r.shiteikou_code AS shiteikou_code
                ,CASE WHEN r.tokucho_kbn = '1' THEN r.tokucho_kou_code_1 END AS ukeirekou_code
                ,CASE WHEN r.tokucho_kbn = '1' THEN NULLIF(r.tokucho_kou_code_2, '') END AS ukeirekou2_code  /* 空文字は受入校②なしとして扱う */
                ,SUM(IFNULL(r.count_age_0, 0)) AS shiteikou_count_age_0
                ,SUM(IFNULL(r.count_age_1, 0)) AS shiteikou_count_age_1
                ,SUM(IFNULL(r.count_age_2, 0)) AS shiteikou_count_age_2
                ,SUM(IFNULL(r.count_age_3, 0)) AS shiteikou_count_age_3
                ,SUM(IFNULL(r.count_age_4, 0)) AS shiteikou_count_age_4
                ,SUM(IFNULL(r.count_age_5, 0)) AS shiteikou_count_age_5
            FROM
                infant_summaries_s1 AS r
            WHERE 1 = 1
                AND r.year = #{year}
            GROUP BY
                 r.year
                ,r.shiteikou_code
                ,CASE WHEN r.tokucho_kbn = '1' THEN r.tokucho_kou_code_1 END
                ,CASE WHEN r.tokucho_kbn = '1' THEN NULLIF(r.tokucho_kou_code_2, '') END
        ) AS t

        /* 指定校の学校名・教育委員会コード（按分率登録と共通） */
        LEFT JOIN (
            <include refid="com.yce.daoMapper.InfantAnbunMapper.sqlSchoolCodeMaster" />
        ) AS s1
            ON  s1.year        = t.year
            AND s1.school_code = t.shiteikou_code

        /* 受入校①の学校名・教育委員会コード（按分率登録と共通） */
        LEFT JOIN (
            <include refid="com.yce.daoMapper.InfantAnbunMapper.sqlSchoolCodeMaster" />
        ) AS s2
            ON  s2.year        = t.year
            AND s2.school_code = t.ukeirekou_code

        /* 受入校②の学校名・教育委員会コード（按分率登録と共通） */
        LEFT JOIN (
            <include refid="com.yce.daoMapper.InfantAnbunMapper.sqlSchoolCodeMaster" />
        ) AS s3
            ON  s3.year        = t.year
            AND s3.school_code = t.ukeirekou2_code

        /* 対象年度の採用按分率（学校別按分率設定） */
        LEFT JOIN (
            <include refid="sqlFixAnbunRate" />
        ) AS a
            ON  a.shitei_school_code =   s1.school_code
            AND a.ukeire_school_code  =   s2.school_code
            <![CDATA[ AND a.ukeire2_school_code <=> s3.school_code ]]>  /*受入校②なし（NULL）同士も一致させる */
            /* 受入校②が学校マスタ未登録（s3がNULL）の場合に、受入校1校の組み合わせと一致させないため */
            AND (t.ukeirekou2_code IS NULL) = (a.ukeire2_school_code IS NULL)

        ORDER BY
             t.shiteikou_code
            ,t.ukeirekou_code    /* 受入なし（null）は指定校の先頭行 */
            ,t.ukeirekou2_code   /* 受入校②なし（null）が先頭 */
    </select>

    <!--
        2次集計結果リスト（集計実行で保存した infant_summaries_s2）
        ・受入校①②の学校コードは「空文字＝受入なし」で保存しているため、nullに戻して返す
        ・学校名は学校マスタから取得する
        ■テーブル別名
          r ：infant_summaries_s2（2次集計結果）
          s1：学校マスタ（指定校）、s2：学校マスタ（受入校①）、s3：学校マスタ（受入校②）
    -->
    <select id="selectList_S2_result" resultType="com.yce.dto.infant.InfantSummary_2_DetailDto">
        SELECT
             r.shiteikou_code
            ,s1.school_nm AS shiteikou_nm
            ,NULLIF(r.ukeirekou_code, '')  AS ukeirekou_code
            ,s2.school_nm AS ukeirekou_nm
            ,NULLIF(r.ukeirekou2_code, '') AS ukeirekou2_code
            ,s3.school_nm AS ukeirekou2_nm
            ,r.shiteikou_count_age_0
            ,r.shiteikou_count_age_1
            ,r.shiteikou_count_age_2
            ,r.shiteikou_count_age_3
            ,r.shiteikou_count_age_4
            ,r.shiteikou_count_age_5
            ,r.shiteikou_count_age_total AS shiteikou_count_total
            ,r.anbun_rate
            ,r.anbun_count_age_0
            ,r.anbun_count_age_1
            ,r.anbun_count_age_2
            ,r.anbun_count_age_3
            ,r.anbun_count_age_4
            ,r.anbun_count_age_5
            ,r.anbun_count_age_total     AS anbun_count_total
            ,r.anbun2_rate
            ,r.anbun2_count_age_0
            ,r.anbun2_count_age_1
            ,r.anbun2_count_age_2
            ,r.anbun2_count_age_3
            ,r.anbun2_count_age_4
            ,r.anbun2_count_age_5
            ,r.anbun2_count_age_total    AS anbun2_count_total
            ,r.result_count_age_0
            ,r.result_count_age_1
            ,r.result_count_age_2
            ,r.result_count_age_3
            ,r.result_count_age_4
            ,r.result_count_age_5
            ,r.result_count_age_total    AS result_count_total
        FROM
            infant_summaries_s2 AS r

        /* 指定校の学校名（按分率登録と共通） */
        LEFT JOIN (
            <include refid="com.yce.daoMapper.InfantAnbunMapper.sqlSchoolCodeMaster" />
        ) AS s1
            ON  s1.year        = r.year
            AND s1.school_code = r.shiteikou_code

        /* 受入校①の学校名（按分率登録と共通） */
        LEFT JOIN (
            <include refid="com.yce.daoMapper.InfantAnbunMapper.sqlSchoolCodeMaster" />
        ) AS s2
            ON  s2.year        = r.year
            AND s2.school_code = r.ukeirekou_code

        /* 受入校②の学校名（按分率登録と共通） */
        LEFT JOIN (
            <include refid="com.yce.daoMapper.InfantAnbunMapper.sqlSchoolCodeMaster" />
        ) AS s3
            ON  s3.year        = r.year
            AND s3.school_code = r.ukeirekou2_code

        WHERE
            r.year = #{year}

        ORDER BY
             r.shiteikou_code
            ,r.ukeirekou_code    /* 受入なし（空文字）は指定校の先頭行 */
            ,r.ukeirekou2_code   /* 受入校②なし（空文字）が先頭 */
    </select>

    <!-- 集計表2次テーブル 対象年度のデータを削除（集計実行時の洗替用） -->
    <delete id="deleteSummary_2">
        DELETE FROM
            infant_summaries_s2
        WHERE
            year = #{year}
    </delete>

    <!--
        集計表2次テーブル バルクインサート
        ※受入校①②の学校コードは主キーのためNULLにできない。受入なしの場合は空文字で保存する
    -->
    <insert id="insertSummary_2">
        INSERT INTO infant_summaries_s2
        (
             year
            ,shiteikou_code
            ,shiteikou_count_age_0
            ,shiteikou_count_age_1
            ,shiteikou_count_age_2
            ,shiteikou_count_age_3
            ,shiteikou_count_age_4
            ,shiteikou_count_age_5
            ,shiteikou_count_age_total
            ,anbun_rate
            ,ukeirekou_code
            ,anbun_count_age_0
            ,anbun_count_age_1
            ,anbun_count_age_2
            ,anbun_count_age_3
            ,anbun_count_age_4
            ,anbun_count_age_5
            ,anbun_count_age_total
            ,ukeirekou2_code
            ,anbun2_rate
            ,anbun2_count_age_0
            ,anbun2_count_age_1
            ,anbun2_count_age_2
            ,anbun2_count_age_3
            ,anbun2_count_age_4
            ,anbun2_count_age_5
            ,anbun2_count_age_total
            ,result_count_age_0
            ,result_count_age_1
            ,result_count_age_2
            ,result_count_age_3
            ,result_count_age_4
            ,result_count_age_5
            ,result_count_age_total
        )
        VALUES
        <foreach collection="dataList" item="data" separator="," >
            (
             #{year}
            ,#{data.shiteikou_code}
            ,#{data.shiteikou_count_age_0}
            ,#{data.shiteikou_count_age_1}
            ,#{data.shiteikou_count_age_2}
            ,#{data.shiteikou_count_age_3}
            ,#{data.shiteikou_count_age_4}
            ,#{data.shiteikou_count_age_5}
            ,#{data.shiteikou_count_total}
            ,#{data.anbun_rate}
            ,IFNULL(#{data.ukeirekou_code}, '')    /* 受入なしは空文字 */
            ,#{data.anbun_count_age_0}
            ,#{data.anbun_count_age_1}
            ,#{data.anbun_count_age_2}
            ,#{data.anbun_count_age_3}
            ,#{data.anbun_count_age_4}
            ,#{data.anbun_count_age_5}
            ,#{data.anbun_count_total}
            ,IFNULL(#{data.ukeirekou2_code}, '')   /* 受入校②なしは空文字 */
            ,#{data.anbun2_rate}
            ,#{data.anbun2_count_age_0}
            ,#{data.anbun2_count_age_1}
            ,#{data.anbun2_count_age_2}
            ,#{data.anbun2_count_age_3}
            ,#{data.anbun2_count_age_4}
            ,#{data.anbun2_count_age_5}
            ,#{data.anbun2_count_total}
            ,#{data.result_count_age_0}
            ,#{data.result_count_age_1}
            ,#{data.result_count_age_2}
            ,#{data.result_count_age_3}
            ,#{data.result_count_age_4}
            ,#{data.result_count_age_5}
            ,#{data.result_count_total}
            )
        </foreach>
    </insert>

    <!-- 2次集計 実行情報取得 -->
    <select id="selectOne_S2_ExecuteInfo" resultType="com.yce.entities.InfantS2Entity">
        SELECT
             year
            ,update_user_id
            ,update_user_nm
            ,update_date
        FROM
            infant_summaries_s2_info
        WHERE 1 = 1
            AND year = #{year}
        LIMIT 1
    </select>

    <!-- 2次集計 実行情報 登録/更新 -->
    <insert id="updateInsert_S2_ExecuteInfo">
        INSERT INTO
            infant_summaries_s2_info
        (
             year
            ,regist_user_id
            ,regist_user_nm
            ,regist_event_id
            ,regist_date
            ,update_user_id
            ,update_user_nm
            ,update_event_id
            ,update_date
        ) VALUES (
             #{year}
            ,#{uToken.user_id}
            ,#{uToken.user_nm}
            ,#{uToken.event_id}
            ,CURRENT_TIMESTAMP()
            ,#{uToken.user_id}
            ,#{uToken.user_nm}
            ,#{uToken.event_id}
            ,CURRENT_TIMESTAMP()
        )
        ON DUPLICATE KEY UPDATE
             update_date     = VALUES(update_date)
            ,update_user_id  = VALUES(update_user_id)
            ,update_user_nm  = VALUES(update_user_nm)
            ,update_event_id = VALUES(update_event_id)
    </insert>

    <sql id="sqlFixAnbunRate">
        <!--
        対象年度の採用按分率
        「指定校：受入校①：受入校②」（教育委員会コード）ごとに1行（受入校1校の場合、受入校②はNULL）
        ※同じ組み合わせが複数行あっても1行に集約されるように集計関数で取得（人数が倍にならないように）
        -->
        SELECT
             shitei_school_code
            ,ukeire_school_code
            ,ukeire2_school_code
            ,MAX(fix_anbun_rate)   AS anbun_rate
            ,MAX(fix_anbun_rate_2) AS anbun2_rate
        FROM
            infant_anbun_setting
        WHERE
            year = #{year}
        GROUP BY
             shitei_school_code
            ,ukeire_school_code
            ,ukeire2_school_code
    </sql>

</mapper>
