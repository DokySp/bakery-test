# 차이 · 위험 분석 (Wagtail 2.16 · Django 4.0 · Python 3.10 → Wagtail 8.1 · Django 6 · Python 3.12)

기준 시점: `bakerydemo` 2022-04-11 원본 (`legacy-start`) 정적 분석 및 설치 패키지 소스 확인 결과.

## 1. 올리기를 직접 막는 것 (설치 · 기동 · 임포트 · 마이그레이션 차단)

| 구분 | 막는 원인 | 영향 (왜 막히나) | 근거 (파일:줄) |
|---|---|---|---|
| **의존성 상한 고정** | `Django<4.1`, `wagtail<2.17`, `wagtailfontawesome<1.2`, `django-debug-toolbar<4` 고정 | 목표 버전 설치 자체를 막으며, `wagtail 2.16`은 `Pillow<10`을 강제해 Python 3.12 설치도 차단. `debug-toolbar 3.x`는 Django 5·6 미지원(`urls.py`·`base.py`에서 무조건 로드) | `requirements/base.txt:1-5`, `bakerydemo/settings/base.py:66`, `bakerydemo/settings/base.py:78`, `bakerydemo/urls.py:5`, `bakerydemo/urls.py:24` |
| **`wagtail.core` 제거** | Wagtail 5.0에서 `wagtail.core` 모듈·앱 제거(`wagtail`로 평탄화) | `INSTALLED_APPS` 및 앱 코드 9곳 임포트 시 `ModuleNotFoundError`로 기동 불가 | `bakerydemo/settings/base.py:60`, `bakerydemo/urls.py:9`, `bakerydemo/base/models.py:16-17`, `bakerydemo/base/blocks.py:3-5`, `bakerydemo/base/templatetags/navigation_tags.py:3`, `bakerydemo/base/management/commands/load_initial_data.py:8`, `bakerydemo/blog/models.py:14-15`, `bakerydemo/breads/models.py:10-11`, `bakerydemo/locations/models.py:9-11`, `bakerydemo/search/views.py:5` |
| **마이그레이션의 `wagtail.core` 및 `CharBlock(classname=...)`** | 기존 마이그레이션 8개가 `wagtail.core.blocks`/`fields`를 임포트하고, 제거된 `CharBlock(classname='title')` 인자를 직렬화함 | `manage.py migrate`·`test` 실행 시 마이그레이션 그래프 로딩 단계에서 `ModuleNotFoundError` / `TypeError` 발생 | `bakerydemo/base/migrations/0001_initial.py:8-9` (L58, L72, L87, L118), `bakerydemo/base/migrations/0002_auto_20170329_0055.py:6-7` (L22, L27, L32, L37), `bakerydemo/blog/migrations/0001_initial.py:10-11` (L33, L46), `bakerydemo/blog/migrations/0003_auto_20170329_0055.py:6-7` (L22), `bakerydemo/breads/migrations/0001_initial.py:8-9` (L39, L51), `bakerydemo/breads/migrations/0003_auto_20170329_0055.py:6-7` (L22), `bakerydemo/locations/migrations/0001_initial.py:9-10` (L45, L60), `bakerydemo/locations/migrations/0003_auto_20170329_0055.py:6-7` (L22) |
| **구형 `edit_handlers`·전용 패널 제거** | Wagtail 5.0에서 `wagtail.admin.edit_handlers`, `wagtail.images.edit_handlers.ImageChooserPanel`, `wagtail.snippets.edit_handlers.SnippetChooserPanel`, `StreamFieldPanel` 제거 | 모델 임포트 시 `ModuleNotFoundError` / `ImportError` (`wagtail.admin.panels.FieldPanel` 등으로 교체 필요) | `bakerydemo/base/models.py:8-19` (L60, L129–130, L253–265, L320–321, L356–357), `bakerydemo/blog/models.py:13-18` (L38, L82–83, L156), `bakerydemo/breads/models.py:7-14` (L127–128, L174), `bakerydemo/locations/models.py:10-13` (L123, L169–170) |
| **`CharBlock(classname=...)` 제거** | `FieldBlock` 계열의 `classname` 인자가 제거되고 `form_classname`으로 대체됨 | `HeadingBlock` 정의 로딩 시 `TypeError: unexpected keyword argument 'classname'` | `bakerydemo/base/blocks.py:26` |
| **`wagtail.contrib.modeladmin` 제거** | Wagtail 6.0에서 코어에서 완전 제거 | `/admin/`은 범위 밖이어도 `INSTALLED_APPS`와 훅 자동 탐색으로 서버·테스트 기동 자체가 `ModuleNotFoundError`로 중단 | `bakerydemo/settings/base.py:57`, `bakerydemo/base/wagtail_hooks.py:1-2` (L24–72) |
| **`wagtailfontawesome` 비호환** | 설치 소스 확인 결과 내부에서 `pkg_resources`·`wagtail.core.hooks` 임포트 + `format_html(mark_safe(...))` 무인자 호출 | ① Python 3.12(`setuptools` 미기본설치)·Wagtail 5+에서 기동 시 `ModuleNotFoundError` ② Django 6.0에서 인자 없는 `format_html()` 호출 제거로 렌더링 시 `TypeError` | `requirements/base.txt:4`, `bakerydemo/settings/base.py:65`, `bakerydemo/templates/includes/head.html:30-31` *(패키지 내부: `.venv/Lib/site-packages/wagtailfontawesome/wagtail_hooks.py:2-14`, `.venv/Lib/site-packages/wagtailfontawesome/templatetags/wagtailfontawesome.py:13-19`)* |
| **`wagtail.search.models.Query` 제거** | Wagtail 6.0에서 `Query`가 `wagtail.search.models`에서 제거(`wagtail.contrib.search_promotions.models`로 이전) | `urls.py`가 `search.views`를 최상위에서 임포트하므로 URL 로딩·기동 단계에서 `ImportError` | `bakerydemo/search/views.py:6`, `bakerydemo/urls.py:11` |
| **운영·배포 설정의 구버전 고정/제거 설정** | `STATICFILES_STORAGE`·`DEFAULT_FILE_STORAGE`(Django 5.1 제거), `elasticsearch5` 백엔드(Wagtail 제거), 2019~2022년 운영 패키지·Python 3.9/3.10 고정 | 로컬 `dev.py` 기동은 직접 안 막지만, `production.py`·`requirements.txt`·Docker 경로 실행 시 즉시 실패 | `bakerydemo/settings/production.py:54`, `bakerydemo/settings/production.py:92`, `bakerydemo/settings/production.py:101`, `bakerydemo/settings/production.py:110`, `requirements/production.txt:2-15`, `runtime.txt:1`, `Dockerfile:1` (L33) |

### 추가 정리 대상 설정 · 패키지
- `django-dotenv==1.4.1` (`requirements/base.txt:2`, `manage.py:5-9`, `bakerydemo/wsgi.py:12-16`): 미유지보수 패키지이며 Python 3.12 환경에서 `setuptools` 빌드 의존 확인 필요.
- `USE_L10N = True` (`bakerydemo/settings/base.py:152`): Django 5.0에서 제거됨(항상 활성화).
- `WAGTAILSEARCH_BACKENDS['default']['INDEX']` (`bakerydemo/settings/base.py:182`): Wagtail 8.0에서 `INDEX_PREFIX`로 대체됨.
- `BASE_URL` (`bakerydemo/settings/dev.py:8`, `bakerydemo/settings/production.py:34`): Wagtail 5.0에서 `WAGTAILADMIN_BASE_URL`로 교체됨.

---

## 2. 올리면 깨질 수 있는 기능

| 기능 | 깨질 수 있는 이유 | 근거 (파일:줄) |
|---|---|---|
| **전 페이지 렌더링 및 아이콘 UI** (푸터·브레드크럼·홈 CTA 화살표) | `wagtailfontawesome` 제거 후 템플릿 태그를 남기면 전 페이지 `TemplateSyntaxError`, 태그만 빼고 대체 아이콘(SVG/CSS)을 안 넣으면 푸터 소셜·브레드크럼 홈·홈 히어로 CTA 화살표가 모두 깨짐 | `bakerydemo/templates/includes/head.html:30-31`, `bakerydemo/templates/includes/footer.html:9-28`, `bakerydemo/templates/tags/breadcrumbs.html:11`, `bakerydemo/templates/base/home_page.html:16`, `bakerydemo/static/css/main.css:849-852` |
| **사이트 검색 (`/search/`) 및 검색 기록** | `Query`가 `wagtailsearch`→`wagtailsearchpromotions`로 이동해 `bakerydemodb` 일괄 마이그레이션 시 기존 검색 쿼리·조회수 데이터(`Query`, `QueryDailyHits`)가 유실되거나 테이블 전환 충돌 가능. 또한 DB 검색 백엔드 색인 테이블 변경으로 `update_index` 미실행 시 검색 결과 누락·오류 가능 | `bakerydemo/search/views.py:26-41`, `bakerydemo/settings/base.py:44`, `bakerydemo/settings/base.py:179-184`, `bakerydemo/base/fixtures/bakerydemo.json:1142-1188` |
| **기존 DB(`bakerydemodb`) 페이지 본문(StreamField) 및 코어 데이터** | Wagtail 2.16(`TextField` StreamField·`wagtailcore` 0066)에서 8.1(`JSONField` 전용 StreamField·`Revision`·`GroupPagePermission` 개편)로 다중 메이저를 한 번에 마이그레이션하면 스키마 불일치나 기존 데이터 손실 위험(사전 백업 필수) | `bakerydemo/settings/base.py:116-121`, `bakerydemo/base/models.py:124-126` (L174–176, L306–308, L350), `bakerydemo/blog/models.py:70-72`, `bakerydemo/breads/models.py:101-103`, `bakerydemo/locations/models.py:142-144` |
| **초기 데이터 적재 (`load_initial_data`)** | 픽스처에 제거된 모델(`wagtailsearch.query`, `wagtailsearch.querydailyhits`)과 구 스키마(`wagtailcore.grouppagepermission` 등)가 포함되어 있어 새 DB 적재 시 역직렬화 실패 | `bakerydemo/base/management/commands/load_initial_data.py:41-42`, `bakerydemo/base/fixtures/bakerydemo.json:1142-1188` |
| **문의 폼 (`/contact-us/`)** | `AbstractEmailForm`·`AbstractFormField`의 필드 정의(`to_address`·`default_value`·`field_type`)와 `FormSubmission.form_data` JSON 저장 구조가 Wagtail 3~8 사이에 변경되어 마이그레이션 누락 시 폼 제출·저장(`POST`) 오류 가능 | `bakerydemo/base/models.py:330-367`, `bakerydemo/base/migrations/0001_initial.py:35-66`, `bakerydemo/templates/base/form_page.html:27-51` |
| **블로그·빵·매장 목록 및 매장 상세 페이지** | `get_context(self, request)`에 `*args, **kwargs`가 빠져 있어 `Page.serve()`·`RoutablePageMixin` 등에서 추가 인자를 넘길 때 `TypeError` 발생 위험 | `bakerydemo/blog/models.py:170-175`, `bakerydemo/breads/models.py:208-216`, `bakerydemo/locations/models.py:114-119`, `bakerydemo/locations/models.py:201-206` |
| **외부 연동 API (`/api/v2/pages/`, `/api/v2/images/`, `/api/v2/documents/`)** | `wagtail.api.v2`는 8.1에서도 지원되나 `djangorestframework`·`django-filter`의 Django 6 호환 버전 정합성이 필요하며, 2.16→8.1 사이 응답 메타/필드 구조 변화로 기존 API 기대값과 불일치할 수 있음 | `bakerydemo/api.py:1-15`, `bakerydemo/urls.py:23`, `bakerydemo/settings/base.py:55`, `bakerydemo/settings/base.py:62` |
| **모바일 메뉴(`☰`) 접기 및 드롭다운** *(구형 JS 정리 시)* | `jQuery 1.12.4`·`bootstrap.js 3.3.7` 제거/교체 시 `data-toggle="collapse"`·`data-toggle="dropdown"`을 대체 구현하지 않으면 모바일 메뉴와 하위 메뉴 열기가 동작하지 않음 | `bakerydemo/templates/base.html:42-43`, `bakerydemo/templates/includes/header.html:8`, `bakerydemo/templates/includes/header.html:23`, `bakerydemo/templates/tags/top_menu.html:7` |

---

## 3. 오탐 제외(유지 가능) 및 실제 업그레이드 환경에서 확인할 항목

### 유지 가능 확인 항목
- 템플릿의 `{% load wagtailcore_tags %}`와 모델 FK의 `'wagtailcore.Page'` 앱 레이블
- `BlogIndexPage`의 `@route` 데코레이터 (`bakerydemo/blog/models.py:181-182` — Wagtail 4.0부터 `@re_path` 별칭으로 유지)
- `FieldPanel` / `MultiFieldPanel`의 `classname` 인자 (`FieldBlock`/`CharBlock`과 달리 패널에서는 유지)
- StreamField 블록 템플릿의 `{{ self }}` 참조

### 실제 8.1 · Django 6 환경에서 확인이 필요한 미확인 항목
1. `bakerydemo/base/migrations/0004_auto_20180522_1856.py:22`의 `models.Q(_negated=True, name__in=['Root'])`가 Django 6.0(CVE-2025-64459 패치 이후) 마이그레이션 실행 시 정상 통과하는지 여부.
2. `bakerydemo/settings/base.py:182`의 `'INDEX': 'bakerydemo'`를 Wagtail 8.1의 `database` 검색 백엔드가 거부하는지 무시하는지 여부.
3. 기존 `bakerydemodb`에 Wagtail 2.16→8.1 마이그레이션을 한 번에 적용할 때 `wagtailcore`·`wagtailsearch`·`wagtailsearchpromotions`·`wagtailimages` 마이그레이션 실행 순서 충돌 및 `Query`/`QueryDailyHits` 데이터 삭제 여부 (`migrate --plan`으로 사전 확인 필요).
4. `/api/v2/pages/`·`/api/v2/images/`의 실제 JSON 응답 필드·값 변화량 (2.16 원본 응답과 8.1 응답의 직접 비교 필요).
