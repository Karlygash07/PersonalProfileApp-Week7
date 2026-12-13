# 7-апта: нақты тест нәтижелерінің есебі

Жоба: PersonalProfileApp (ASP.NET Core MVC, .NET 8, SQLite)
Тексеру күні: 2026-12-13
Тексеру нұсқасы: Release publish
Тексеру ортасы: оқшауланған loopback SQLite дерекқоры, `http://127.0.0.1:5097`
IIS: бұл машинада нақты IIS worker/site орнатылмады, сондықтан IIS deployment жасалмады.

«Өтті» мәртебесі тек нақты Browser/HTTP тексеруден, migration/build/publish нәтижесінен немесе сервер журналынан дәлел алған сценарийлерге берілді.

| ID | Бастапқы шарт | Нақты қадамдар | Күтілетін нәтиже | Нәтиже | Дәлел |
|---|---|---|---|---|---|
| T01 | Оқшауланған SQLite; тіркелу бетін ашуға болады | Реалды browser тіркеуі: email/password өрістерін толтырып submit | Пайдаланушы Student рөлімен құрылып, студенттер тізімі ашылады | **Өтті** | [Admin тізімі](screenshots/admin-student-list.png), [кіру беті](screenshots/17-identity-login.png) |
| T02 | Тест пайдаланушы; дұрыс емес пароль | Бірнеше wrong-password попыткасы және бесініші әрекет | Жалпы қате және бес талпыныстан кейін lockout | **Өтті** | [Lockout screenshot](screenshots/identity-lockout.png); Browser body-да «Кіру уақытша бұғатталды» |
| T03 | Student тіркеліп кірді | `/Students/Create`, `/Students/Edit/1`, direct POST `/Students/Delete/1` | Create/Edit/Delete үшін AccessDenied | **Өтті** | Create/Edit URL-і AccessDenied; Delete fetch final URL `Account/AccessDenied` |
| T04 | Admin bootstrap бар; Admin кірді | Admin арқылы студент Create/Edit/Delete | Admin-only батырмалар және CRUD өзгереді | **Өтті** | [Admin list](screenshots/admin-student-list.png); Browser CRUD нәтижелері |
| T05 | Аты немесе мамандық бойынша іздеу | Browser: `Асыл` және `Информатика` іздеу | Тек сәйкес студенттер | **Өтті** | [Нәтиже скриншоты](screenshots/02-search-result.png); Browser аты және мамандық шарты true |
| T06 | `а` шарты 5-тен көп нәтиже | Page 1/2/3 ашу | `searchString` бет сілтемелерінде сақталады | **Өтті** | [Search/pagination](screenshots/06-search-pagination.png); URL `searchString=а&pageNumber=2`, UI `Бет 2 / 3` |
| T07 | Дұрыс PNG және JPEG test-файлдары | Create формасына PNG және JPEG жүктеу | Екі файл `<img>` ретінде көрінеді | **Өтті** | [Valid JPEG/PNG](screenshots/07-valid-jpeg-png.png); Browser img count PNG=1, JPEG=1 |
| T08 | `.txt`, `.gif`, fake `.png` бар | Үшеуін Create формасына жүктеу | Кеңейтім/MIME/magic bytes қатесі; дерекқорға файл жазылмайды | **Өтті** | [Invalid uploads](screenshots/08-invalid-types.png); Browser txt/gif/fake барлығы validation алынды |
| T09 | Production environment; Error route | Release app-тен `/Home/Error` және CSS HTTP тексеру | Жалпы Error беті, жауапта stack trace жоқ | **Өтті** | HTTP Error 200, `ErrorHasStackTrace=false` |
| T10 | Release publish; migration қолданылған SQLite | Publish бумасынан Production loopback серверін іске қосу | Login/CSS/student list іске қосылады | **Өтті** | HTTP Login 200, CSS 200, [Identity login](screenshots/17-identity-login.png) |
| T11 | Create міндетті өрістер бос | Browser: бос Create submit | Үш Required хатары; студент құрылмайды | **Өтті** | [Required fields](screenshots/11-required-fields.png); Browser T11=true |
| T12 | PNG бар Student; Edit Specialty бос | Edit Specialty-ті бос қалдырып submit | Required қате және бұрынғы `/uploads/...png` сақталады | **Өтті** | [Invalid Edit](screenshots/12-invalid-edit-avatar.png); old/new src бірдей |
| T13 | 2,097,153 байт PNG | Browser Create upload | 2 MB-шек қатесі; студент/файл сақталмайды | **Өтті** | [Oversize](screenshots/13-oversize.png); Browser T13=true |
| T14 | Суретсіз Student | Create → Edit → Delete browser | Үш операция суретсіз жұмыс істейді; Delete соңында табылмайды | **Өтті** | [No-image CRUD](screenshots/14-no-image-crud-final.png); created=true, edited=true, deleted=true |
| T15 | Layout CSS link бар | Production серверінен `/css/site.css` GET | HTTP 200 және CSS жауап | **Өтті** | HTTP CSS 200, length 2198 |

## Ақаулар: нақты себебі → шешімі → қайта тексеру

1. **Edit валидациясынан кейін аватар жоғалуы**
   - Файл: `PersonalProfileApp/Controllers/StudentsController.cs`
   - Себеп: POST Edit барысында жай model binding ProfileImagePath-ты сақтамай, ModelState invalid болғанда студент моделі бұрынғы DB жолынсыз қайта көрсетілген.
   - Шешімі: invalid тармаққа дейін existing student жүктеліп, `student.ProfileImagePath = existing.ProfileImagePath` қайта тағайындалды.
   - Қайта тексеру: T12-де бұрынғы `/uploads/5728...png` src invalid edit жауапында да сол src болды.
2. **Multipart 2 MB шегі action-ге жетпей қалған**
   - Файл: `PersonalProfileApp/Controllers/StudentsController.cs:87-88`, `:148-149`
   - Себеп: request/form limit және action image limit бір шек болғанда multipart қате HTTP 400-мен action-валидацияға жетпей қалуға болады.
   - Шешімі: request limit 3 MB, image service 2 MB ретінде қалды.
   - Қайта тексеру: T13-де 2,097,153 байт файл Browser-де HTTP 200 validation бетіне жетіп, «2 MB» қатесін берді.
3. **Layout-та CSS 404**
   - Файл: `PersonalProfileApp/Views/Shared/_Layout.cshtml:7`, `PersonalProfileApp/wwwroot/css/site.css`
   - Себеп: layout CSS-ке сілтесе, жариялау бумасында файл болмаса немесе файл каталогтан тыс ішкісайта қосылса 404 болады.
   - Шешімі: CSS wwwroot ішінде қосылып, publish құрамында болды және layout `asp-append-version` қолданды.
   - Қайта тексеру: T15 `/css/site.css` HTTP 200, 2198 байт қайтарды.
4. **Бастапқы Identity/Student/Admin бөлу**
   - Файл: `PersonalProfileApp/Program.cs:11-18`, `PersonalProfileApp/Controllers/StudentsController.cs`
   - Себеп: Identity, role және server action authorization жоқ.
   - Шешімі: Identity services, Student/Admin ролі, Student registration және Admin-only Create/Edit/Delete атрибуттары қосылды.
   - Қайта тексеру: T01-T04 Browser-де Student AccessDenied және Admin CRUD қаралды.

## Migration және орта

- `dotnet ef migrations list`-те екі migration `Pending` ретінде көрінді.
- `dotnet ef database update` оқшауланған `identity-test.db`-ға екі migration-ды қолмен қолдады.
- `Database.Migrate`/startup migration іске қосылмады.
- Нәтижеден кейін isolated DB және test uploads өшірілді.

## Dotnet тексеру

- `dotnet restore PersonalProfileApp.sln`: сәтті.
- `dotnet build PersonalProfileApp.sln --no-restore`: 0 Warning, 0 Error.
- `dotnet publish ... -c Release -o .\publish`: сәтті.
- `dotnet test PersonalProfileApp.sln --no-build`: репозиторийде test project табылмағандықтан тест runner сценарийін іске қоспады; нақты Browser/HTTP T01-T15 нәтижелері жоғарыда берілді.
