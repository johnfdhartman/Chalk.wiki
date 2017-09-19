* Root
  * NavBar
    - State: `session`
  * MainPage
    * FrontPage
      - State: `session, lessons, errors`
      - Route: `/#/`
    * Whiteboard + WhiteboardContainer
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
      * UserInfo + UserInfoContainer
        -State: `users[:userId]`
      * LessonThumbnail + LessonThumbnailContainer
        -State: `lessons[:lessonId]`
    * Index + IndexContainer
      - State: `lessons'
      - Route: `/#/lessons/all`
      * LessonThumbnail
  * Footer

