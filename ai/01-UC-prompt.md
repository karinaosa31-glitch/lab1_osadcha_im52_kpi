**Запит користувача 1:** Ознайомся з описом прецедентів та сформуй код для діаграми в `PlantUML`  
  - **Що видав AI:** Код для UC діаграма яку можна побачити в коміті [79a630e](https://github.com/karinaosa31-glitch/lab1_osadcha_im52_kpi/commit/79a630e328b5ea7df38b0b505e3686220f71a2cd).Код для PlantUML:
    
  <details/>
  <summary>Розгорнути згенерований код PlantUML</summary>
    
> ```plantuml
  > @startuml
  > left to right direction
  > skinparam nodesep 16
  > skinparam ranksep 65
  > skinparam backgroundColor #ffffff
  > skinparam defaultFontName "Segoe UI", Arial, sans-serif
  > skinparam defaultFontSize 13
  > skinparam defaultFontColor #1f2328
  > skinparam shadowing false
  > skinparam actorStyle hollow
  >
  > skinparam actor {
  >   BackgroundColor #f6f8fa
  >   BorderColor #0969da
  >   BorderThickness 1.6
  >   FontColor #1f2328
  >   FontStyle bold
  > }
  >
  > skinparam rectangle {
  >   BackgroundColor #f6f8fa
  >   BorderColor #d0d7de
  >   BorderThickness 1.5
  >   FontColor #0969da
  >   FontSize 15
  >   FontStyle bold
  >   RoundCorner 14
  > }
  >
  > skinparam usecase {
  >   BackgroundColor #ffffff
  >   BorderColor #0969da
  >   BorderThickness 1.3
  >   FontColor #1f2328
  >   Padding 8
  > }
  >
  > skinparam arrow {
  >   Color #57606a
  >   FontColor #0969da
  >   FontSize 11
  >   Thickness 1.3
  > }
  >
  > actor "Читач\n(Reader)" as Reader
  > actor "Відвідувач\n(Guest)" as Guest
  > actor "Бібліотекар\n(Librarian)" as Librarian
  >
  > Reader --|> Guest : <<generalization>>
  >
  > rectangle "Бібліотечна система (library.kpi)" {
  >   usecase "UC-03: Переглянути свої видачі,\nтерміни та штрафи" as UC03
  >   usecase "UC-02: Дізнатися про наявність\nвільних примірників" as UC02
  >   usecase "UC-01: Знайти книгу\nв каталозі" as UC01
  >   usecase "UC-04: Зареєструвати\nчитача" as UC04
  >   usecase "UC-05: Видати книгу\nчитачеві" as UC05
  >   usecase "UC-06: Прийняти повернення\nпримірника" as UC06
  >   usecase "UC-07: Погасити\nштраф" as UC07
  >
  >   UC02 .> UC01 : <<extend>>
  >   UC05 .> UC01 : <<include>>
  >   UC04 .> UC05 : <<extend>>
  > }
  >
  > Reader -- UC03
  > Guest -- UC02
  > Guest -- UC01
  >
  > Librarian -- UC04
  > Librarian -- UC05
  > Librarian -- UC06
  > Librarian -- UC07
  > @enduml
  > ```

</details>
  
  - **Помилка:** Діаграма виглядає заплутано бо `UC-05` опинився в самому низу. Через це пунктирна стрілка `«include»` до `UC-01` тягнеться через усю схему,  перетинає інші зв'язки, а підписи `«include»` та `«extend»` накладаються один на одного. 
  - **Виправлення:** В коміті нова діаграма [c37c028](https://github.com/karinaosa31-glitch/lab1_osadcha_im52_kpi/commit/c37c0282037f5f37929c32b9a9b905f4b3ae0a95). Для кращої читабельності достатньо при визначенні акторів в коді для PlantUML поставити Бібліотекаря вище за читача та відвідувача, тоді надлишкові перетини зв'язків зникають і діаграма стає зрозумілішою. 
