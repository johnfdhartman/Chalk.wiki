* Root
  * NavBar
    - State: `session`
  * MainPage
    - State: `session`
    * FrontPage
      - State: `session, lessons`
    * Whiteboard
      - State: `session, lessons[:lessonId]`
      * Clock
        - State: `lessons[:lessonId]`
      * MarkerTools
        - State: `lessons[:lessonId]`
      * Controls
        - State: `lessons[:lessonId]`
    * Profile
      - State: `session, lessons, users[:userId]`
      * UserInfo
        - `users[:userId]`
      * LessonThumbnail
        - `lessons[:lessonId]`
  * Footer

