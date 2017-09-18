* Root
  * NavBar
    - State: `session`
  * MainPage
    - State: `session`
    * FrontPage
      - State: `session, lessons, errors`
      - Route: `/#/`
    * Whiteboard
      - State: `session, lessons[:lessonId]`
      - Route: `/#/lessons/:id` or `/#/lessons/new`
      * Clock
        - State: `lessons[:lessonId]`
      * MarkerTools
        - State: `lessons[:lessonId]`
      * Controls
        - State: `lessons[:lessonId]`
    * Profile
      - State: `session, lessons, users[:userId]`
      - Route: `/#/users/userId`
      * UserInfo
        -State: `users[:userId]`
      * LessonThumbnail
        -State: `lessons[:lessonId]`
    * Index
      - State: `lessons'
      - Route: `/#/lessons/all`
      * LessonThumbnail
  * Footer

