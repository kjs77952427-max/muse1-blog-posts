# muse1-blog-posts

안세회계법인 영등포지점 네이버 블로그(`https://blog.naver.com/ansetax_`) PC 자동 발행기가 내려받는 **공개 글 미러**입니다.

- `blog-autopost/posts/YYYY-MM-DD/` — `post.json`, `img1.png`, `img2.png`, `img3.png`
- 매일 09:00 스케줄 작업이 비공개 저장소 `muse1` 에 올린 글과 같은 날짜 폴더를 이곳에도 푸시합니다.
- `git` 이 없는 PC의 발행기(`publish_naver_blog.py`)는 이 저장소의 `main.zip` 을 내려받아, 발행 기록(`published_local.json`)에 없는 가장 최근 날짜의 글을 네이버 블로그에 발행합니다.
