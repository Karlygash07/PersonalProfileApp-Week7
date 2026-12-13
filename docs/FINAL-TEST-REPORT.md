# 7-апта: нақты тест нәтижелері

**Жоба:** PersonalProfileApp (ASP.NET Core MVC, .NET 8, SQLite, EF Core)

**Тексеру күні:** 2026-12-13

**Тексеру ортасы:** оқшауланған SQLite дерекқоры; Release publish; Production loopback: `http://127.0.0.1:5097`

**IIS:** бұл машинада IIS/ W3SVC орнатылмаған. IIS deployment жасалмады. Төмендегі Browser/HTTP нәтижелер тек loopback Release publish үшін.

**Нақты evidence:**

- Машиналық Playwright/Chromium нәтижесі: [T-browser-evidence.json](screenshots/T-browser-evidence.json)
- [Identity login](screenshots/17-identity-login.png)
- [Student тіркелуі](screenshots/T01-real-registration.png)
- [Lockout](screenshots/T02-lockout.png)
- [Student authorization](screenshots/T03-student-access.png)
- [JPEG/PNG](screenshots/T07-valid-jpeg-png.png)
- [Invalid upload](screenshots/T08-invalid-types.png)
- [Required fields](screenshots/T11-required-fields.png)
- [Invalid Edit avatar](screenshots/T12-invalid-edit-avatar.png)
- [Oversize](screenshots/T13-oversize.png)
- [No-image CRUD](screenshots/T14-no-image-crud-final.png)
- [Release student list](screenshots/T10-release-student-list.png)

| ID | Бастапқы шарт | Нақты қадамдар | Күтілетін нәтиже | Орындалу уақыты | Фактілі нәтиже | Дәлел | Мәртебе |
|---|---|---|---|---|---|---|---|
| T01 | Оқшауланған migration DB және атаусыз тест Student | `/Account/Register`-тен уақытша тест аккаунтын тіркеу | Аккаунт Student рөлімен жасалып, CRUD батырмалары көрінбейді | 2026-12-13, browser сеансы | Тіркелу және Student UI расталды | [T01 screenshot](screenshots/T01-real-registration.png); evidence JSON `T01_registered=true`, `T01_roleStudentUi=true` | Өтті |
| T02 | Student тіркелген; account lockout қосулы | Дұрыс емес парольмен бес login POST | Жалпы қате; бес талпыныстан соң lockout | 2026-12-13, browser сеансы | Бес әрекеттен кейін lockout хабарын нақты алды | [T02 screenshot](screenshots/T02-lockout.png); evidence JSON `T02_wrongPassword=true`, `T02_locked=true` | Өтті |
| T03 | Student рөлінде кіру | Create/Edit direct GET және Delete UI | Create/Edit 403/AccessDenied, Delete батырмасы көрінбей/POST серверде рұқсатсыз | 2026-12-13, browser сеансы | Үш тексеріс те Student үшін рұқсатты емес | [T03 screenshot](screenshots/T03-student-access.png); evidence JSON `T03_*` мәндері true | Өтті |
| T04 | Admin bootstrap env арқылы жасалған | Admin login және Create/Edit/Delete интерфейсі | Admin батырмаларын көреді және CRUD іске асады | 2026-12-13, browser сеансы | Admin login және Create link пайда болды | Evidence JSON `T04_adminLogin=true`, `T04_createLink=true` | Өтті |
| T05 | Мамандық «Информатика» бар студенттер бар | Іздеу өрісіне `Асыл`, содан кейін `Информатика` жіберу | Аты/мамандық шарты сәйкес жазбаларды ғана береді | 2026-12-13, browser сеансы | Екі іздеу шарты да сәйкес студенттерді қайтарды | [T05 screenshot](screenshots/T05-specialty-search.png); evidence JSON `T05_*` true | Өтті |
| T06 | Іздеу `а`, нәтижеден 5-тен көп | Page 1/2 сілтемелерін ашу | `searchString` бет сілтемелерінде сақталады | 2026-12-13, browser сеансы | Келесі сілтемесі және URL ішінде searchString/pageNumber расталды | [T06 screenshot](screenshots/T06-search-pagination.png); evidence JSON true | Өтті |
| T07 | Жарамды 1x1 PNG және JPEG magic-byte тест файлдары | Admin Create-ға әр файлды жүктеу | Екі файл да .png/.jpg, MIME және magic bytes арқылы өтеді | 2026-12-13, browser сеансы | PNG және JPEG екеуі `<img src="/uploads/...">` ретінде көрінді | [T07 screenshot](screenshots/T07-valid-jpeg-png.png); evidence JSON `T07_*` true | Өтті |
| T08 | `.txt`, `.gif`, fake `.png` тест файлдары | Әр файлды Create multipart upload-қа жіберу | Қабылданбайды, дерекқорға/`wwwroot/uploads`-қа сақталмайды | 2026-12-13, browser сеансы | Үш жарамсыз түр үшін де бөлек validation расталды | [T08 screenshot](screenshots/T08-invalid-types.png); evidence JSON `T08_*` true | Өтті |
| T09 | Production loopback және `/Home/Error` route бар | `/Home/Error` HTTP GET | Жалпы қате беті, stack trace/diagnostics жоқ | 2026-12-13, HTTP/Browser | HTTP 200, response мәтінінде stack trace табылмады | Evidence JSON `T09_errorStatus=200`, `T09_noStackTrace=true` | Өтті |
| T10 | Release publish + migration DB жұмыс істейді | Publish DLL/loopback серверін іске қосу | Login/CSS/Student list HTTP 200 | 2026-12-13, Release smoke | Login 200; CSS 200; Student list 200; студент тізімі көрінді | [T10 screenshot](screenshots/T10-release-student-list.png); evidence JSON | Өтті |
| T11 | Admin Create беті | Үш міндетті өрісті бос қалдырып POST | Аты, тегі және мамандық Required хабарлары шығады | 2026-12-13, browser сеансы | Үш Required хабар да нақты Playwright DOM/body-дан тексерілді | [T11 screenshot](screenshots/T11-required-fields.png); evidence JSON true | Өтті |
| T12 | PNG бар студент; Edit specialty бос | Invalid Edit POST | ескі `ProfileImagePath` өзгермей, сурет Edit бетінде сақталады | 2026-12-13, browser сеансы | Required қате және бұрынғы/жаңа avatar `src` бірдей | [T12 screenshot](screenshots/T12-invalid-edit-avatar.png); evidence JSON true | Өтті |
| T13 | 2,097,153 байт `.png` тест файлы | Admin Create-қа oversize файлды жіберу | «2 MB» validation қате; студент/файл жоқ | 2026-12-13, browser сеансы | 2 MB validation нақты алынды | [T13 screenshot](screenshots/T13-oversize.png); evidence JSON true | Өтті |
| T14 | Суретсіз Admin Create/Edit/Delete | Суретсіз студентті құру, өзгерту және өшіру | Барлық үш CRUD операциясы суретсіз өтеді | 2026-12-13, browser сеансы | Create/Edit row табылды және Delete кейін row табылмады | [T14 screenshot](screenshots/T14-no-image-crud-final.png); evidence JSON `T14_*` true | Өтті |
| T15 | Layout статикалық CSS сілтемесі бар | Production loopback `/css/site.css` GET | HTTP 200 | 2026-12-13, HTTP/Browser | CSS HTTP 200 | Evidence JSON `T15_css=200` | Өтті |

## Нақты бұзылған ақаулар және қайта тексеру

1. **Layout-те CSS статикалық ресурсының сәйкессіздігі**
   - Файл/сілтемелер: `PersonalProfileApp/Views/Shared/_Layout.cshtml:7`, `PersonalProfileApp/wwwroot/css/site.css`
   - Себебі: бұған дейін layout CSS бумасына дұрыс сілтемейді немесе publish бумасында статикалық файл жоқ деп күмән туындады.
   - Шешімі: `~/css/site.css` және `asp-append-version="true"` қолданылып, файл `wwwroot` ішінде publish-қа енгізілді.
   - Қайта тексеру: T15 `/css/site.css` жауапты HTTP 200 қайтарды.

2. **Edit валидациясынан соң ProfileImagePath жоғалуы**
   - Файл/сілтемелер: `PersonalProfileApp/Controllers/StudentsController.cs`
   - Себебі: invalid POST-та binder жаңа model жолын толтырмайды және бұрынғы DB мәні қайта байланыстырылмайды.
   - Шешімі: invalid тармақта `student.ProfileImagePath = existing.ProfileImagePath` тағайындалды.
   - Қайта тексеру: T12-де міндетті өріс қатесінде PNG `src` бұрынғы жолымен сақталды.

3. **Жалпы браузер submit Logout батырмасын басуы**
   - Файл/дәлел: Browser тесттегі Create/Edit парағында жалпылама `button[type="submit"]` Layout Logout формасын таңдап, тестті login-ге қайтадырды.
   - Себебі: Playwright селекторы бөлім/формаға қысқартылмаған.
   - Шешімі: Create үшін нақты Create action формасы, Edit үшін `main form` селекторы қолданылды.
   - Қайта тексеру: T11-T14 Create/Edit Browser POST сценарийлері толығымен өтіп, evidence JSON шықты.

4. **2 MB шектеуінен бұрын мүмкін request 400**
   - Файл/сілтемелер: `PersonalProfileApp/Controllers/StudentsController.cs`
   - Себебі: action request/form limit пен file validation шектері келісілмей, multipart HTTP 400 беріп кетуі мүмкін.
   - Шешімі: multipart limit 3 MB, image service limit 2 MB.
   - Қайта тексеру: T13 Browser POST нәтижесінде 2 MB validation хабарын алды.

## EF migration

- Migration тізімі: `20261202142005_AddProfileImagePath (Pending)`, `20261207182000_AddIdentityAndRoles (Pending)` жаңа DB үшін.
- Екі migration оқшауланған SQLite дерекқорына manual түрде қолданылды.
- `dotnet ef migrations add AddIdentityAndRoles` командасы бар migration атауы себебімен жаңадан файл құрамады; қосымша migration қолданысқа шақырылмады.
- `Database.Migrate()`/startup migration жоқ.

## Dotnet

- `dotnet restore PersonalProfileApp.sln`: сәтті.
- `dotnet build PersonalProfileApp.sln --no-restore`: **0 Warning, 0 Error**.
- `dotnet publish PersonalProfileApp.sln -c Release -o .\publish`: сәтті.
- `dotnet test PersonalProfileApp.sln --no-build`: solution ішінде test project табылмады; идентификаторлы Browser/HTTP сценарийлерімен Playwright қолданылды.
- Тесттілеуден кейін isolated DB және `publish/wwwroot/uploads` ішіндегі тест файлдары тазаланды.
