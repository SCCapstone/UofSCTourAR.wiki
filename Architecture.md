## Models
* Achievements
    > * id: string 
    > * pointsNeeded: int, number of points that will unlock the achievement 
    > * currentPoints: int, points acquired to contribute to unlocking the achievement
    > * unlocked: boolean, true when pointsNeeded is met or exceeded 
* History
    > * history: queue, displays the 15 most recently visited sites in reverse chronological order
* TourStop
    > * siteName: string, 
    > * location: coordinates
    > * siteInfo: text, displays information concerning 
    > * quizPassed: boolean, true if the quiz question was answered correctly 
* Quiz
    > * quizBank: array of quizzes
    > * quiz: array containing a question and answer options for each site's quiz
    > * quizQuestion: string
    > * quizAnswers: strings
    > * correctAnswer: true only for the correct answer

<br>

## Views
<b>Home Pages</b>
<br>
<img src="https://i.imgur.com/5KNUXgJ.png" height="400" align ="left" id="homepage">
<img src="https://i.imgur.com/vbacz52.png" height="400" align="center" id="navbar">
<br>
<br>
<b>Tours</b>
<br>
<img src="https://i.imgur.com/sN9ugfx.png" height="400" align="left" id="2dmap">
<img src="https://i.imgur.com/BKJm0EP.png" height="400" id="arview">
<img src="https://i.imgur.com/oFtm9Yi.png" height="400" id="infoscreen">
<img src="https://i.imgur.com/9Ub6fwx.png" height="400" id="quiz">
<br><br> 
<b>App Information</b>
<br>
<img src="https://i.imgur.com/vleeMZK.png" height="400" id="history">
<img src="https://i.imgur.com/qpoUgrr.png" height="400" id="search">
<img src="https://i.imgur.com/ottXq65.png" height="400" id="achievements">
<img src="https://i.imgur.com/cijt1Sz.png" height="400" id="faq"> 
<br>
<br>
<b>Maintaining State</b> 
<br>
iOS State Preservation will record the configuration and current objects in memory of our App before it is closed. When the user returns to the app, the configuration and relevant objects will be restored on subsequent app launches. This functionality saves time for the user and offers a better user experience.
<br>
<hr>
<p> <b>Note: </b>Because of the nature of our app, we will not need to utilize a database or complex backend. Thus, there is no database schema or list of common queries included in this milestone.</p>
