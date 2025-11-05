
## 주문생성
주문이 생성되면 다음의 경로로 전송됩니다.

오버로드에 새로 사이트를 등록하면 전송합니다. 다음과같이 `https://printcitymes.wepnp.com/API/v1/external` URL을 등록하면 아래와 같은 고정된 경로로 전송됩니다.

```http
POST https://printcitymes.wepnp.com/API/v1/external/orderapi/OrderCreate
```

설명이 `none`이면 사용하지 않는 필드입니다.
```json5
{
    // none
    "specVersion": 0,
    // pk: OrderLine id
    "id": 13491106,
    // OrderLienNumber
    "number": "PT-220616-492421",
    // 실제사이트 주문번호
    "originGroupNumber": "PTH-220616-00705-01",
    // 주문그룹중 몇번째 주문인지(0부터시작)
    "caseIndex": 0,
    // 실제사이트 주문번호-순서
    "originNumber": "PTH-220616-00705-01-01",
    // 제품내용
    "title": "시티실용음악",
    // 제품내용 상세
    "subtitle": "시티실용음악",
    // 회원ID
    "memberUid": "biztest",
    // 회원이름
    "memberName": "시티디자인",
    // 회원회사이름
    "memberCompanyName": "시티디자인",
    // 회원이메일
    "memberEmail": "printcity@printcity.co.kr",
    // 회원전화
    "memberPhone": "02-2285-1009",
    // 회원핸드폰
    "memberMobile": "02-2285-1009",
    // none
    "isLegacy": false,
    // none
    "isPrintbe": null,
    // none
    "partInitial": "PT",
    // none
    "partName": "메가프린트",
    // PDF파일중 이 OrderLine이 참조해야하는 페이지 시작지점(1부터시작)
    // ex: 양면인 주문 3건일때 이 주문이 두번째 주문(caseIndex==1) 이면 3,
    "startPageNumber": 1,
    // 주문상태: [OrderStatus] 참조
    "orderStatus": 503,
    // 제품 대분류 요약
    "categoryDescription": "/일반지 명함",
    // 제품 상세분류 요약
    "productDescription": "/스노우화이트-250g /무광코팅-양면 /명함 86×52 /양면8도 /500매 - 1건",
    // 후가공 전체 요약
    "addedworkDescription": "",
    // 사이즈 정보 요약
    "sizeDescription": "88×54",
    // 수량
    "quantity": 500.00,
    // 수량 장수
    "sheets": 500,
    // 주문건수
    "caseCount": 1,
    // 생성일
    "createdDate": "2022-06-16T14:20:03.94",
    // 마지막 수정일
    "lastModifiedDate": "2022-06-16T14:22:54.41",
    // 접수일
    "receiptDate": "2022-06-16T14:22:09.52",
    // none
    "importedDate": "2022-06-16T14:22:38.547",
    // 수정일
    "updateDate": "2022-06-16T14:22:38.547",
    // 취소여부
    "isCanceled": false,
    // 취소일
    "cancelDate": null,
    // 취소자
    "cancelerName": null,
    // 배송대행여부
    "useSenderAddress": false,
    // 발송인주소
    "senderAddress": {
        "name": "메가프린트",
        "zip": "04549",
        "addr1": "서울시 중구 마른내로 65(인현동2가)",
        "addr2": "1층",
        "phone": "02-1588-2565"
    },
    // 송신인주소
    "receiverAddress": {
        "name": "시티디자인",
        "zip": "17588",
        "addr1": "서울시 중구 을지로 18길 31(인현동1가, 프린트시티인쇄센터)",
        "addr2": "1층 시티디자인",
        "phone": "02-2285-1009"
    },
    // 배송메모
    "deliveryMemo": "",
    // 배송방법코드
    "deliveryKindCode": "DK_DVM53",
    // 배송방법내용
    "deliveryKindText": "3호차",
    // 메모
    "memo": "",
    // 작업자메모
    "workMemo": null,
    // 결제여부
    "isPaid": true,
    // 제품가격
    "totalAmount": 4000.00,
    // 세금
    "tax": 400.00000,
    // 배송비
    "deliveryFee": 0.00,
    // 주문총액
    "totalDue": 4400.00,
    // 회원잔액
    "balance": 96680.00,
    // 재작업여부
    "isRework": false,
    // 재작업일때 이전 주문번호
    "reworkPreNum": null,
    // 재작업사유 대분류
    "reworkReason1": null,
    // 재작업사유 소분류
    "reworkReason2": null,
    // 재작업 상세
    "reworkDetails": null,
    // 재작업일때 이전 주문총액
    "reworkPreTotalDue": null,
    // none
    "isFileExists": false,
    // none
    "fileStatus": 10,
    // none
    "fileErrorStatus": 0,
    // 파일마지막 수정일자
    "fileLastModifiedDate": "2022-06-16T14:22:34.323",
    // 파일업로드 일자
    "fileResolvedDate": "2022-06-16T14:22:54.413",
    // none
    "fileConflictedDate": null,
    // 파일사이즈(byte)
    "fileSize": 315859,
    // 파일이름
    "fileName": "pth-220603-88308-01.pdf",
    // 파일URL
    "pdfUrl": "http://overlord-order-pdf.s3.ap-northeast-2.amazonaws.com/9E00/pth-220603-88308-01.pdf",
    // 제품사이즈
    "width": 86.0,
    "height": 52.0,
    // 재단마진
    "cutMargin": 1.0,
    // 편집사이즈
    "editWidth": 88.0,
    "editHeight": 54.0,
    // 재단사이즈
    "cutWidth": 86.0,
    "cutHeight": 52.0,
    // 별사이즈여부
    "isCustomSize": false,
    // 가로세로 회전여부
    "isWHSwapped": null,
    // 페이지수: 단면1, 양면2
    "pageCount": 2,
    // 뒷면여부
    "hasBackSide": true,
    // 앞면도수
    "frontColor": 4,
    // 뒷면도수
    "backColor": 4,
    // 배경있음여부
    "hasBackGround": false,
    // none
    "frontMaskCount": 0,
    // none
    "backMaskCount": 0,
    // none
    "legacyWorkerNum": null,
    // 작업자이름
    "workerName": "시스템",
    // none
    "_SpecialOptionsSerializedData": "{}",
    // 실제사이트구분코드
    "siteCode": "PT",
    // 실제사이트이름
    "siteText": "메가-본사",
    // 제품대분류 코드
    "categoryCode": "CA_NC",
    // 제품대분류 이름
    "categoryText": "명함",
    // 제품소분류 코드
    "productCode": "MP_GNC",
    // 제품소분류 이름
    "productText": "일반지 명함",
    // 재질코드(종이)
    "materialCode": "MT_SNW-250",
    // 재질이름
    "materialText": "스노우화이트-250g",
    // 코팅코드
    "coatingCode": "CT_MT-4",
    // 코팅이름
    "coatingText": "무광코팅-양면",
    // 컬러코드
    "colorCode": "CL_44",
    // 컬러이름
    "colorText": "양면8도",
    // 사이즈코드
    "sizeCode": "SZ_NC-86X52",
    // 사이즈이름
    "sizeText": "명함 86×52",
    // 인쇄우선순위코드
    "priorityCode": "PR_01",
    // 인쇄우선순위이름
    "priorityText": "보통",
    // none
    "deferrerUniqueName": null,
    // none
    "deferrerFullName": null,
    // none
    "deferrerLegacyId": null,
    // none
    "deferredDate": null,
    // none
    "restoreDeferrerUniqueName": null,
    // none
    "restoreDeferrerFullName": null,
    // none
    "restoreDeferrerLegacyId": null,
    // none
    "restoreDeferredDate": null,
    // none
    "impositionErrorMessage": null,
    // none
    "isMapped": true,
    // 임포지션이 적용된 수량
    "usedSheets": 0,
    // 임포지션에 들어가지 않은 수량
    "remainedSheets": 500,
    // none
    "thumbnailPrefix": "pth-220616-00705-01",
    // none
    "specialOptions": {},
    // 후가공전체
    "addedworks": [
        {
            // 후가공코드
            "addedworkCode": "AW_GUD",
            // 후가공이름
            "addedworkText": "귀도리",
            // 후가공가격
            "price": 2000,
            // 후가공설명
            "description": "귀도리(4mm) 귀도리 4π 1번 2번 3번 4번"
        }
    ],
    // none
    "addedFiles": [],
    // none
    "impositions": [],
    // 주문상태변경 히스토리
    "histories": [
        {
            // none
            "orderLineId": 13496131,
            // 변경사원ID
            "actorUniqueName": "orderbatch",
            // 변경사원이름
            "actorFullName": "주문배치",
            // 변경사원유니ID
            "actorLegacyId": "system",
            // 수정일
            "updateDate": "2022-06-17T10:42:56.923",
            // 이전 주문상태
            "before": 200,
            // 변경된 주문상태
            "after": 503,
            // 변경이유
            "description": "파일확인"
        }
    ],
    // 임포지션에 사용할수 있는 수량
    "usableSheets": 500
}
```

## 주문상태 변경
주문의 상태가 변경되면 전송됩니다.

```http
POST https://printcitymes.wepnp.com/API/v1/external/orderapi/OrderUpdateStatus
```

```json5
{
    // 주문번호
    "orderNumber": "EC-220921-962118",
    // 주문상태
    "orderStatus": 610,
    // 변경자
    "legacyUserId":"e99993",
    // 사이트
    "siteCode": "EC",
    "siteText": "이카드"
}
```

### 주문상태 (OrderStatus)
```json5
0,   // 대기
200, // 파일점검완료
503, // 조판대기
510, // 조판완료
513, // 출력대기
515, // 출력완료
520, // 인쇄완료
523, // 재단완료
531, // 코팅완료
535, // 봉투가공중
540, // 후가공중
541, // 오시/미싱완료
542, // 귀도리완료
543, // 박완료
544, // 도무송완료
550, // 접지완료
560, // 외주후가공중
590, // 제품생산완료
600, // 포장완료
602, // 발송대기
610, // 배송중
620, // 배송완료
900, // 에러
901, // 매핑이 안됨
902, // 배치 보류
903, // 직접 보류
999  // 취소됨
```


## 판생성
판 생성될때 전송됩니다.

```http
POST https://printcitymes.wepnp.com/API/v1/external/panapi/PanCreate
```

## 판수정
판 수정될때 전송됩니다.

```http
POST https://printcitymes.wepnp.com/API/v1/external/panapi/PanUpdate
```

판생성 및 판수정시 다음 데이터가 전송됩니다.

```json5
{
  "pan": {
    // 판번호
    "number": "CIGOO-230118-0010",
    "groupNumber": "CIGOO-230118-0010",

    // 판제목
    "title": "일반지 명함/무광코팅-양면/스노우화이트-250g/양면8도/200매",
    // 제품코드
    "productCode": "MP_GNC",
    // 제품이름
    "productText": "일반지 명함",
    // 재질코드
    "materialCode": "MT_SNW-250",
    // 재질이름
    "materialText": "스노우화이트-250g",
    // 종이사이즈코드
    "paperSizeCode": "PS_B23",
    // 종이사이즈이름
    "paperSizeText": "사륙2절-760x545",
    // 종이사이즈 가로세로
    "paperSizeWidth": 760.0,
    "paperSizeHeight": 545.0,
    // 코팅코드
    "coatingCode": "CT_MT-4",
    // 코팅이름
    "coatingText": "무광코팅-양면",
    // 주문사이즈코드
    "orderSizeCode": "SZ_CUSTOM",
    // 주문사이즈이름
    "orderSizeText": "별사이즈",
    // 컬러도수코드
    "colorCode": "CL_44",
    // 컬러도수이름
    "colorText": "양면8도",
    // 인쇄기코드
    "printingMachineCode": "PM_RYO-002",
    // 인쇄기이름
    "printingMachineText": "Ryobi 760",
    // CTP코드
    "ctpMachineCode": "CM_01",
    // CTP이름
    "ctpMachineText": "CTP 머신 1",
    // 우선순위코드
    "priorityCode": "PR_03",
    // 우선순위이름
    "priorityText": "심야판",
    // 판매출
    "totalAmount": 308299.96,
    // 재작업비용
    "reworkTotalAmount": 0.0,
    // none
    "frontMaskCount": 0,
    "backMaskCount": 0,
    // none
    "isBooklet": false,
    // 돈땡여부
    "isDonddang": false,
    // 양면여부
    "isDoubleSide": true,
    // 판수량
    "sheets": 200,
    // none
    "sheetsFactor": 200,
    // none
    "lossRate": 0.0,
    // 메모
    "memo": null,
    // 뒷면칼선 사용여부
    "hasDomusong": false,
    // 독판여부
    "isSingle": false,
    // 가상판여부
    "isVirtual": false,
    // None = 0, // 인쇄안함 Offset = 10, // 옵셋인쇄 Master = 20, // 마스터인쇄 Digital = 30, // 디지털인쇄 Plotter = 40, // 실사출력
    "printingKind": 10,
    // panid
    "id": 819498,
    // 취소여부
    "isCanceled": false,
    // none
    "panCancelReason": 0,
    // none
    "isSubcontract": false,
    // 판생성자
    "creatorUniqueName": "jm9060",
    "creatorFullName": "박신",
    "creatorLegacyId": "d02021",
    // 마지막 수정자
    "modifierUniqueName": "f00202",
    "modifierFullName": "유형주 양경일",
    "modifierLegacyId": "F00202",
    "lastModifiedDate": "2023-01-18T08:40:06.747+09:00",
    // 임포지션일자
    "impositionDate": "2023-01-17T23:14:59.69+09:00",
    // 파일생성일자
    "fileCreatedDate": "2023-01-17T23:16:36.413+09:00",
    // 판출고일자
    "expectedDoneDate": "2023-01-18T00:00:00+09:00",
    // 판생성일
    "createdDate": "2023-01-17T23:13:37.377+09:00",
    // 취소일자
    "cancelDate": null,
    // 판상태 (아래 참조)
    "panStatus": 1999,
    // 에러메시지
    "errorMessage": null,
    // none
    "isPanDataUploaded": true,
    // 생산 or 하청
    "subContracts": [
      {
        // 생산종류
        "subContractKindCode": "SK_COT",
        "subContractKindText": "코팅",
        // 생산시설
        "subContractCompanyCode": "SC_S2132",
        "subContractCompanyText": "(주)프린트시티양면무광코팅"
      },
      {
        "subContractKindCode": "SK_CTP",
        "subContractKindText": "CTP",
        "subContractCompanyCode": "SC_S1620",
        "subContractCompanyText": "(주)프린트시티출력 760"
      },
      {
        "subContractKindCode": "SK_CUT",
        "subContractKindText": "재단",
        "subContractCompanyCode": "SC_S1681",
        "subContractCompanyText": "(주)프린트시티재단"
      },
      {
        "subContractKindCode": "SK_PRT",
        "subContractKindText": "인쇄",
        "subContractCompanyCode": "SC_S1643",
        "subContractCompanyText": "(주)프린트시티 760 일반"
      }
    ]
  },
  // 임포지션
  "impositions": [
    {
      "id": 14342314,
      // 주문사이트
      "orderLineSiteCode": "PT",
      // 주문번호
      "orderLineNumber": "PT-230117-567180",
      // 주문 원래사이트 번호
      "orderLineOriginNumber": "PTH-230117-08068-01-01",
      // 판번호
      "panNumber": "CIGOO-230118-0010",
      // 주문그룹의 몇번째 건인지 (0부터시작)
      "caseIndex": 0,
      // 주문수량
      "sheets": 200,
      // 주문의 페이지수 (단면1 양면2)
      "pageCount": 2,
      // 객체생성일
      "createdDate": "2023-01-17T23:14:59.997+09:00"
    },
    {
      "id": 14342315,
      "orderLineSiteCode": "PT",
      "orderLineNumber": "PT-230117-567181",
      "orderLineOriginNumber": "PTH-230117-08068-01-02",
      "panNumber": "CIGOO-230118-0010",
      "caseIndex": 1,
      "sheets": 200,
      "pageCount": 2,
      "createdDate": "2023-01-17T23:15:00+09:00"
    },
    ...
  ]
}
```

## 판상태변경
판의 상태가 변경되면 전송됩니다.

```http
POST https://printcitymes.wepnp.com/API/v1/external/panapi/PanUpdateStatus
```

```json5
{
    // 판번호
    "panNumber": "CIGOO-230118-0010",
    // 판상태
    "panStatus": 3999,
    // 주문상태
    "orderStatus": 520,
    // 변경자
    "legacyUserId": "e99993",
    // 인쇄기코드(인쇄완료일때만)
    "printMachineCode": "",
    // 재단기코드 (재단완료일때만)
    "cuttingMachineCode": "",
    // 코팅기코드 (코팅완료일때만)
    "coatingMachineCode": "",
    // 도무송기계코드 (도무송완료일때만)
    "domusongMachineCode": "",
}
```


### 판상태 (PanStatus)
```json5
1000, // 임포지션 시작됨
1200, // 판데이터 수정됨
1890, // 가상판 작업중
1950, // 판파일 생성에러
1960, // 판파일 요청
1999, // 임포지션 완료
2000, // 출력 시작됨
2999, // 출력 완료
3000, // 인쇄 시작됨
3500, // 인쇄 앞면완료
3501, // 인쇄 뒷면완료
3999, // 인쇄 완료
4000, // 판후가공 시작됨
4100, // 판코팅 시작됨
4199, // 판코팅 완료
4200, // 판부분코팅 시작됨
4299, // 판부분코팅 완료
4300, // 판에폭엠보 시작됨
4399, // 판에폭엠보 완료
4400, // 판도무송 시작됨
4499, // 판도무송 완료
4500, // 판반칼 시작됨
4599, // 판반칼 완료
4999, // 판후가공 완료
5000, // 재단 시작됨
5999, // 재단 완료
6000, // 후가공 시작됨
6999, // 후가공 완료
9999, // 취소됨
10000, // 삭제됨
```


## 판취소
판이 취소되면 전송됩니다.

```http
POST https://printcitymes.wepnp.com/API/v1/external/panapi/PanCancel
```

```json5
{
    // 판번호
    "panNumber": "CIGOO-230118-0010"
}
```
