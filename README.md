# STOCK AI — 국내 주식 인텔리전스

GitHub Pages용 정적 웹앱입니다.

## 배포 방법
1. GitHub에서 새 Public repository를 만듭니다. 예: `stock-ai`
2. 이 폴더의 `index.html`과 `README.md`를 저장소 루트에 업로드합니다.
3. 저장소의 **Settings → Pages**로 이동합니다.
4. **Deploy from a branch**를 선택하고 `main` / `/ (root)`를 지정한 뒤 Save를 누릅니다.
5. 몇 분 뒤 `https://사용자이름.github.io/stock-ai/`에서 확인합니다.

## 기능 및 데이터 출처
- 국내 종목 탐색/검색, 관심 종목 로컬 저장
- TradingView 차트 위젯 (외부 서비스 제공 및 거래소별 제공 범위에 따름)
- Google News RSS를 AllOrigins 공개 프록시를 통해 읽는 국내 증시 뉴스 목록
- 뉴스 제목의 단순 키워드 분류 (호재/악재/중립). 생성형 AI 분석이나 수익률 예측이 아닙니다.

## 중요 제한
- 본 앱은 투자 자문/매매 시스템이 아닙니다.
- 실시간 시세, 지연 시간, 거래소 데이터 권한은 TradingView 및 외부 제공자의 정책에 따릅니다.
- 뉴스 프록시는 무료 공개 서비스이며 장애, CORS 제한, 속도 제한이 발생할 수 있습니다.
- 실제 생성형 AI 예측 및 푸시 알림을 구현하려면 별도 백엔드, AI API 키, 시세/뉴스 공급자 계약, 알림 서비스 설정이 필요합니다. API 비밀키를 GitHub Pages 코드에 직접 넣으면 안 됩니다.
