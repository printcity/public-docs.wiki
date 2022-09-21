
## 주문생성
주문이 생성되면 다음의 경로로 전송됩니다.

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

## 주문상태 (OrderStatus)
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
