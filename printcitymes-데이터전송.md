주문이 생성되면 다음의 경로로 전송됩니다.

```http
POST https://printcitymes.wepnp.com/API/v1/external/orderapi/OrderCreate
```

```json5
{
  "specVersion": 0,
  // orderID
  "id": 13960723,
  // 주문번호
  "number": "EC-220921-962118",
  // 기존시스템 주문번호
  "originGroupNumber": "e02209211839",
  // 기존시스템 주문항목번호
  "originNumber": "e0220921183901",
  // 주문그룹중 몇번째 주문인지(0부터시작)
  "caseIndex": 0,
  // 제품상호
  "title": "큐로드-2종",
  // 제품내용
  "subtitle": "큐로드-2종",
  // 회원ID
  "memberUid": "3sung",
  // 회원이름
  "memberName": "오피스디포samsung",
  // 회원회사이름
  "memberCompanyName": "오피스디포samsung",
  // 회원이메일
  "memberEmail": "XXX@XXX.XXX",
  // 회원전화번호
  "memberPhone": "02-6196-6241",
  // 회원핸드폰
  "memberMobile": "010-2887-3640",
  // OLD system주문
  "isLegacy": true,
  // 무시
  "isPrintbe": false,
  // 무시
  "partInitial": "EC",
  // 무시
  "partName": "이카드",
  // PDF파일안에서 현재주문의 위치(1부터시작)
  "startPageNumber": 1,
  // 주문상태
  "orderStatus": 0,
  // 제품 분류
  "categoryDescription": "/일반지 명함",
  // 제품 상세 설명
  "productDescription": "/스노우화이트-216g /무광코팅-양면 /명함 90×50 /양면8도 /200매 - 2건",
  // 후가공설명
  "addedworkDescription": "귀도리(6mm) 귀도리 6mm",
  // 사이즈설명
  "sizeDescription": "92×52",
  // 수량
  "quantity": 200.00,
  // 매수
  "sheets": 200,
  // 건수
  "caseCount": 2,
  // 생성일
  "createdDate": "2022-09-21T10:26:00",
  // 수정일
  "lastModifiedDate": "2022-09-21T10:41:34.01",
  // 접수일
  "receiptDate": "2022-09-21T10:41:34.007",
  // 무시
  "importedDate": "2022-09-21T10:41:34.01",
  // 무시
  "updateDate": "2022-09-21T10:41:34.01",
  // 취소?
  "isCanceled": false,
  // 취소일자
  "cancelDate": null,
  // 취소자
  "cancelerName": null,
  // 발송대행사용?
  "useSenderAddress": true,
  // 보내는이 주소
  "senderAddress": {
    "name": "오피스디포samsung",
    "zip": "135-090",
    "addr1": "서울 강남구 삼성동 154-16",
    "addr2": "청림빌딩 지하1층 오피스디포 삼성점",
    "phone": "02-554-9800"
  },
  // 받는이 주소
  "receiverAddress": {
    "name": "강승원",
    "zip": "07237",
    "addr1": "서울 영등포구 ",
    "addr2": "국회대로70길 18 (한양빌딩) 6층 큐로드",
    "phone": "02-6196-6241"
  },
  // 배송메모
  "deliveryMemo": "",
  // 배송방법코드
  "deliveryKindCode": "DK_DVM02",
  // 배송방법
  "deliveryKindText": "택배선불",
  // 메모
  "memo": "귀도리 6π, -",
  // 작업메모
  "workMemo": null,
  // 지불됨?
  "isPaid": false,
  // 단위가격
  "totalAmount": 3310.00,
  // 세금
  "tax": 0.00000,
  // 배송비
  "deliveryFee": 2500.00,
  // 주문총액
  "totalDue": 13520.00,
  // 회원잔액
  "balance": -6981390.00,
  // 재작업?
  "isRework": false,
  // 재작업 이전주문번호
  "reworkPreNum": "",
  // 재작업사유 대분류코드
  "reworkReason1": "",
  // 재작업사유 소분류코드
  "reworkReason2": "",
  // 재작업 상세
  "reworkDetails": "",
  // 재작업 원주문금액
  "reworkPreTotalDue": 0.00,
  // 파일연결?
  "isFileExists": false,
  // 파일상태
  "fileStatus": 0,
  // 무시
  "fileErrorStatus": 0,
  // 파일마지막수정일자
  "fileLastModifiedDate": null,
  // 파일연결일자
  "fileResolvedDate": null,
  // 파일충돌일자
  "fileConflictedDate": null,
  // 파일사이즈
  "fileSize": 0,
  // 파일이름
  "fileName": "e0220921183901_오피스_2ea.pdf",
  // 파일URL
  "pdfUrl": null,
  // 실제사이즈 가로(무시해도됨)
  "width": 90.0,
  // 실제사이즈 세로(무시해도됨)
  "height": 50.0,
  // 재단마진
  "cutMargin": 1.0,
  // 편집사이즈 가로
  "editWidth": 92.0,
  // 편집사이즈 가로
  "editHeight": 52.0,
  // 재단사이즈 가로
  "cutWidth": 90.0,
  // 재단사이즈 세로
  "cutHeight": 50.0,
  // 별사이즈?
  "isCustomSize": false,
  // 무시
  "isWHSwapped": null,
  // 1건당 페이지수
  "pageCount": 2,
  // 양면여부?
  "hasBackSide": true,
  // 앞면도수
  "frontColor": 4,
  // 뒷면도수
  "backColor": 4,
  // 배경여부? (무시해도됨)
  "hasBackGround": false,
  // 무시
  "frontMaskCount": 0,
  // 무시
  "backMaskCount": 0,
  // 작업자
  "legacyWorkerNum": "e99993",
  // 작업자이름
  "workerName": "자동점검",
  // 무시
  "_SpecialOptionsSerializedData": "{}",
  // 사이트코드
  "siteCode": "EC",
  // 사이트이름
  "siteText": "이카드",
  // 대분류
  "categoryCode": "CA_NC",
  "categoryText": "명함",
  // 소분류
  "productCode": "MP_GNC",
  "productText": "일반지 명함",
  // 종이
  "materialCode": "MT_SNW-216",
  "materialText": "스노우화이트-216g",  
  // 코팅
  "coatingCode": "CT_MT-4",
  "coatingText": "무광코팅-양면",
  // 도수
  "colorCode": "CL_44",
  "colorText": "양면8도",
  // 사이즈
  "sizeCode": "SZ_NC-90X50",
  "sizeText": "명함 90×50",
  // 우선순위
  "priorityCode": "PR_02",
  "priorityText": "긴급",
  // 작업보류자
  "deferrerUniqueName": null,
  "deferrerFullName": null,
  "deferrerLegacyId": null,
  // 작업보류일자
  "deferredDate": null,
  // 무시
  "restoreDeferrerUniqueName": null,
  "restoreDeferrerFullName": null,
  "restoreDeferrerLegacyId": null,
  "restoreDeferredDate": null,
  "impositionErrorMessage": null,
  "isMapped": true,
  // 무시
  "usedSheets": 0,
  // 무시
  "remainedSheets": 200,
  // 무시
  "thumbnailPrefix": "e0220921183901_오피스_2ea",  
  // 무시
  "specialOptions": {},  
  // 후가공리스트
  "addedworks": [
    {
      // 후가공코드
      "addedworkCode": "AW_GUD",
      // 후가공이름
      "addedworkText": "귀도리",
      // 후가공가격
      "price": 2200.00,
      // 설명
      "description": "귀도리(6mm) 귀도리 6mm"
    }
  ],
  // 무시
  "addedFiles": [],
  // 무시
  "impositions": [],
  // 무시
  "histories": [],
  // 무시
  "usableSheets": 200
}
```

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