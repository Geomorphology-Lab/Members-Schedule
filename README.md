# Members-Schedule

지형학 실험실 통합 시간표 (`index.html` 단일 파일).

- 주간 시간표 / 월간 일정표 (실제 날짜 연동, 토·일 포함, 공휴일 표시)
- 정규 수업은 학기 기간(`SEMESTER`, 2026-09-01 ~ 2026-12-21) 동안 매주 반복 표시
- 개인·연구실 전체 일정 등록 → 주간/월간 캘린더에 즉시 반영
- 공유 메모, 공통 공강 보기(일정 있는 시간은 어둡게, 공강은 흰색)

## 저장 방식
- claude.ai 아티팩트로 열면 공유 DB에 저장되어 구성원 모두에게 실시간 공유됩니다.
- GitHub Pages 등 일반 정적 호스팅에서는 각 브라우저(localStorage)에만 저장됩니다.

## 일반 웹사이트 배포 (GitHub Pages)
`main` 브랜치에 push 되면 `.github/workflows/pages.yml`이 자동으로 배포합니다.
(Settings → Pages → Source: **GitHub Actions**)

## 공유 저장 설정 (Supabase, 무료)
1. Supabase에서 새 프로젝트 만들기 (Region: Northeast Asia (Seoul))
2. **SQL Editor**에서 아래 SQL 실행
3. **Project Settings → API**(또는 API Keys)에서 `Project URL`과 `anon public` 키(또는 `sb_publishable_…` 키)를
   `index.html`의 `SUPABASE`에 붙여넣기 (공개되어도 되는 값. `service_role`/secret 키는 절대 넣지 말 것)

```sql
create table if not exists events    (id text primary key, data jsonb not null, updated_at timestamptz default now());
create table if not exists memos     (id text primary key, data jsonb not null, updated_at timestamptz default now());
create table if not exists deadlines (id text primary key, data jsonb not null, updated_at timestamptz default now());

alter table events    enable row level security;
alter table memos     enable row level security;
alter table deadlines enable row level security;

create policy "lab access" on events    for all to anon, authenticated using (true) with check (true);
create policy "lab access" on memos     for all to anon, authenticated using (true) with check (true);
create policy "lab access" on deadlines for all to anon, authenticated using (true) with check (true);

alter publication supabase_realtime add table events, memos, deadlines;
```
주의: 이 정책은 사이트 주소를 아는 사람은 누구나 읽고 쓸 수 있습니다. 필요하면 나중에 로그인으로 제한할 수 있습니다.
