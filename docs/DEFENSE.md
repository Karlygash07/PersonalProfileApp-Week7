# Қорғау: 5–7 минуттық жоспар және 6 слайд

## Демонстрация жоспары (шамамен 6 минут)

| Уақыт | Көрсету |
|---|---|
| 0:00–0:40 | Жобаның мақсаты, MVC құрылымы және қолданылған .NET/SQLite нұсқалары |
| 0:40–1:40 | Тіркелу/кіру, Student рөлімен оқу, Admin әрекетіне рұқсаттың жоқтығын көрсету |
| 1:40–2:40 | Admin арқылы CRUD, іздеу/беттеу және міндетті өрістер валидациясы |
| 2:40–3:30 | JPEG/PNG жүктеу шектеулері: кеңейтім, MIME, magic bytes, 2 MB шегі |
| 3:30–4:20 | Release конфигурациясы, жалпы Error беті, құпия баптаулардың environment variable арқылы берілуі |
| 4:20–5:20 | Backup → миграция → publish → smoke test → rollback тәртібі |
| 5:20–6:00 | Role-based access, қауіпсіз Admin bootstrap шектеуі, келесі қадам және сұрақтар |

Демоға дейін дерекқорды қолмен миграциялап, тест деректерін дайындаңыз. Нақты production құпияларын, connection string-терді немесе жеке деректерді экранға шығармаңыз. Қатені әдейі тек қауіпсіз staging ортада тексеріңіз, production пайдаланушыларына көрсетпеңіз.

## Слайдтардың мазмұны

1. **Мәселе және мақсат** — студент жазбаларын басқару, іздеу, беттеу, сурет.
2. **Архитектура** — MVC controller/view, EF Core Identity DbContext, SQLite, Student/Admin roles, image upload service.
3. **Функционал және тест** — CRUD/іздеу/беттеу, JPEG/PNG тексерісі; 12+ сценарий есебінің күйі.
4. **Қауіпсіздік** — production exception өңдеу, stack trace жасыру, конфигурацияны ортадан беру, upload шектеулері.
5. **Жариялау және қалпына келтіру** — backup, тексерілген миграция, Release publish, IIS Hosting Bundle/No Managed Code, smoke test және rollback.
6. **Нәтиже және шектеулер** — тексерілген сценарийлер, алғашқы Admin-ды құпия орта айнымалыларымен баптау және IIS-ке нақты орналастыру бұл ортада жасалмағанын түсіндіру.

## REFLECTION

### Неліктен Debug production-ready емес

Debug режимінде developer exception page код пен stack trace көрсетуі мүмкін. Қате жолын, settings көзін және кітапханаларды сыртқы пайдаланушыға бермейді деп шығу қауіпті; сондықтан Production/Release жағдайда exception handler жалпы `/Home/Error` бетін ұсынады.

### Migration-ды әр іске қосылымда орындалмауы

Migration-ды қосуды `Program.cs`-те `Database.Migrate()` немесе `EnsureCreated()` жоқ. Әр іске қосылымда автоматты migration deployment downtime, параллель instance қақтығысы және бастапқы дерекқордан жоспарланбаған schema өзгерісіне әкелуі мүмкін. Migration backup/rollback жоспарымен қолмен қойылады.

### Әрі қарай архитектуралық шешімді қалай өзгертемін

Қазіргі MVC + EF Core Identity дизайн сақталатын. Production деңгейінде image upload service үшін separate object storage, migration-ды deployment pipeline/CD task ретінде бөлек орындау, background health check және centralized log/exception sink қосар едім. Identity Provider ретінде Azure Entra немесе external OAuth-ты пайдаланудың қауіпсіздігі жоғары, бірақ академиялық SQLite үлгісі үшін ASP.NET Identity сәйкес.
