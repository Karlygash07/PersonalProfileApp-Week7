# CHECK TEST - 10 бақылау сұрақтары

| № | Сұрақ | Дұрыс жауап |
|---|---|---|
| 1 | Debug және Release арасында қауіпсіздік тұрғысынан негізгі айырмашылық қандай? | Debug дамудағы diagnostics береді және Development exception page қолданылуы мүмкін; Release/Production ақпаратты жасырып, exceptions-ті `/Home/Error` арқылы жалпы беттің көзіне ауыстырады. Release publish қате түзету емес, бірақ құпия орналастыруға дайын жинақ. |
| 2 | Migration-ды HTTP сұрауында немесе әр іске қосылымда автоматты орындаудың қауіптілігі неде? | Дегенерация/қалыптастыруға қарай мұғалімдерге серверді тоқтатпай migration орындауға, бір уақытта бірнеше instance-тің migration жұмыстарын қайталауына, кесте блокировкасына және журналдық жаңартау барысында ұзақ downtime-ға әкелуі мүмкін. |
| 3 | Identity-де жаңа тіркелгі қандай рөлге келеді? | `AccountController.Register` қолданушыны `Student` рөліне қосады; қолданбаны басқару рұқсаты берілмейді. |
| 4 | Create/Edit/Delete кімге сервер тарапынан рұқсат етілді? | `StudentsController` Create/Edit/Delete action-дарына `[Authorize(Roles = IdentitySeed.AdminRole)]` қойылған. UI ішінде де Admin батырмалары тек Admin көрінеді. |
| 5 | Bootstrap Admin қалай құрылады? | Тек `AdminBootstrap:Email` және `AdminBootstrap:Password` конфигурация айнымалылары бір уақытта берілгенде. Олар репозиторийге жазылмайды және қолданба конфигурациядан оқиды. |
| 6 | Сурет жүктеу қандай тексеруден өтеді? | Кеңейтім `.jpg/.jpeg/.png`, MIME `image/jpeg/image/png`, 2 MB шектері және PNG/JPEG magic bytes тексеріледі. Жарамсыз файл дерекқорға немесе `wwwroot/uploads`-қа сақталмайды. |
| 7 | Іздеу мен pagination арасында байланыс қалай сақталады? | View pagination сілтемелерінде `searchString` route value ретінде беріледі және `Index` action сөзімен бірге сұрауды қайта қолданады. |
| 8 | Production хатахабарында stack trace шығу неге қауплі? | Ол сервер құрылымы, migration жолы, файл жолы немесе кітапхана мәліметін сыртқа шығарып, exploit жасауға көмектеседі. Сондықтан production middleware жалпы `/Home/Error` бетіне бағытталады. |
| 9 | IIS Deployment пакетінде қандай негізгі компоненттер қажет? | .NET 8 Hosting Bundle, ANCM/IIS модулі, Application Pool **No Managed Code**, publish бумасына/`wwwroot/uploads` бумасына App Pool identity-ге тиісті permissions. |
| 10 | Migration немесе publish жаңартудан кейін rollback жоспары қандай? | Алдымен дерекқорды және ескі publish бумасын сақтап, migration-ды staging-та тексеру, сақтық көшірмеден немесе алдыңғы publish бумасынан қалпына келтіру және smoke test жүргізу. |
