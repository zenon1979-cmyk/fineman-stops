파인만 셔틀 정류장 안내 — 버셀(Vercel) 배포용 폴더

[처음 한 번]
1. github.com 에 로그인 → 오른쪽 위 ＋ → New repository
   이름: fineman-stops  /  Public 또는 Private 아무거나  → Create repository
2. 새 저장소 화면에서 "uploading an existing file" 링크 클릭
   → 이 폴더(fineman-stops) 안의 파일과 폴더(index.html, stops.json, base.json, logo.png,
     logo_big.png, vercel.json, fonts 폴더, photos 폴더)를 전부 끌어다 놓기 → Commit changes
3. vercel.com 에 GitHub 계정으로 로그인 → Add New… → Project
   → fineman-stops 저장소 옆 Import → 설정은 그대로 두고 Deploy
4. 1분쯤 뒤 나오는 주소(예: fineman-stops.vercel.app)가 새 정류장 안내 페이지예요.

[고칠 때]
GitHub 저장소에서 파일을 바꿔 올리면(Commit) 버셀이 자동으로 다시 배포해요.
