<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Memory Game</title>
    <meta name="description" content="">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet prefetch" href="https://maxcdn.bootstrapcdn.com/font-awesome/4.6.1/css/font-awesome.min.css">
    <link rel="stylesheet prefetch" href="https://fonts.googleapis.com/css?family=Coda">
    <link rel="stylesheet prefetch" href="https://fonts.googleapis.com/css?family=Gloria+Hallelujah|Permanent+Marker" >
    <link rel="stylesheet" href="css/app.css">
</head>
<body>

    <div class="container">
        <header>
            <h1>Memory Game</h1>
        </header>

        <section class="score-panel">
        	<ul class="stars">
        		<li><i class="fa fa-star"></i></li>
        		<li><i class="fa fa-star"></i></li>
        		<li><i class="fa fa-star"></i></li>
        	</ul>

        	<span class="moves">0</span> Move(s)

            <div class="timer">
            </div>

            <div class="restart" onclick=startGame()>
        		<i class="fa fa-repeat"></i>
        	</div>
        </section>

        <ul class="deck" id="card-deck">

 <!--1行第1个开始************************************************************************************-->
            <li class="card" type="1">
                <img src="img/1.png" alt="image">
            </li>
            <li class="card" type="1">
                <img src="img/1.png" alt="image">
            </li>
            <li class="card" type="2">
                <img src="img/2.png" alt="image">
            </li>
            <li class="card" type="2">
                <img src="img/2.png" alt="image">
            </li>
            <li class="card" type="3" >
                <img src="img/3.png" alt="image">
            </li>
            <li class="card open show" type="3">
                <img src="img/3.png" alt="image">
            </li>
            <li class="card" type="4">
                <img src="img/4.png" alt="image">
            </li>
            <li class="card" type="4">
                <img src="img/4.png" alt="image">
            </li>

            <li class="card" type="5">
                <img src="img/5.png" alt="image">
            </li>

            <li class="card" type="5">
                <img src="img/5.png" alt="image">
            </li>

   <!--2行第11个开始************************************************************************************-->
            <li class="card" type="6">
                <img src="img/6.png" alt="image">
            </li>
            <li class="card" type="6">
                <img src="img/6.png" alt="image">
            </li>
            <li class="card" type="7">
                <img src="img/7.png" alt="image">
            </li>

            <li class="card" type="7">
                <img src="img/7.png" alt="image">
            </li>
            <li class="card" type="8">
                <img src="img/8.png" alt="image">
            </li>
            <li class="card" type="8">
                <img src="img/8.png" alt="image">
            </li>
            <li class="card" type="9">
                <img src="img/9.png" alt="image">
            </li>
            <li class="card open show" type="9">
                <img src="img/9.png" alt="image">
            </li>
            <li class="card" type="10">
                <img src="img/10.png" alt="image">
            </li>
            <li class="card" type="10">
                <img src="img/10.png" alt="image">
            </li>

   <!--3行第21个开始************************************************************************************-->
            <li class="card" type="11">
                <img src="img/11.png" alt="image">
            </li>
            <li class="card" type="11">
                <img src="img/11.png" alt="image">
            </li>
          <li class="card" type="12">
                <img src="img/12.png" alt="image">
            </li>

            <li class="card" type="12">
                <img src="img/12.png" alt="image">
            </li>

            <li class="card" type="13">
                <img src="img/13.png" alt="image">
            </li>
            <li class="card" type="13">
                <img src="img/13.png" alt="image">
            </li>
            <li class="card" type="14">
                <img src="img/14.png" alt="image">
            </li>
            <li class="card open show" type="14">
                <img src="img/14.png" alt="image">
            </li>
            <li class="card" type="15">
                <img src="img/15.png" alt="image">
            </li>
            <li class="card" type="15">
                <img src="img/15.png" alt="image">
            </li>

<!--4行第31个开始************************************************************************************-->
            <!--<li class="card" type="16">
                <img src="img/16.png" alt="image">
            </li>

            <li class="card" type="16">
                <img src="img/16.png" alt="image">
            </li>
            <li class="card" type="17">
                <img src="img/17.png" alt="image">
            </li>
            <li class="card" type="17">
                <img src="img/17.png" alt="image">
            </li>
            <li class="card" type="18">
                <img src="img/18.png" alt="image">
            </li>
            <li class="card open show" type="18">
                <img src="img/18.png" alt="image">
            </li>
            <li class="card" type="19">
                <img src="img/19.png" alt="image">
            </li>
            <li class="card" type="19">
                <img src="img/19.png" alt="image">
            </li>
            <li class="card" type="20">
                <img src="img/20.png" alt="image">
            </li>

            <li class="card" type="20">
                <img src="img/20.png" alt="image">
            </li>-->

 <!--5行第41个开始************************************************************************************-->
            <!--<li class="card" type="21">
                <img src="img/21.png" alt="image">
            </li>
            <li class="card" type="21">
                <img src="img/21.png" alt="image">
            </li>
            <li class="card" type="22">
                <img src="img/22.png" alt="image">
            </li>
            <li class="card open show" type="22">
                <img src="img/22.png" alt="image">
            </li>
            <li class="card" type="23">
                <img src="img/23.png" alt="image">
            </li>
            <li class="card" type="23">
                <img src="img/23.png" alt="image">
            </li>
            <li class="card" type="24">
                <img src="img/24.png" alt="image">
            </li>

            <li class="card" type="24">
                <img src="img/24.png" alt="image">
            </li>
            <li class="card" type="25">
                <img src="img/25.png" alt="image">
            </li>
            <li class="card" type="25">
                <img src="img/25.png" alt="image">
            </li>-->

 <!--6行第51个开始************************************************************************************-->
            <!--<li class="card" type="26">
                <img src="img/26.png" alt="image">
            </li>
            <li class="card" type="26">
                <img src="img/26.png" alt="image">
            </li>
            <li class="card" type="27">
                <img src="img/27.png" alt="image">
            </li>
            <li class="card open show" type="27">
                <img src="img/27.png" alt="image">
            </li>
            <li class="card" type="28">
                <img src="img/28.png" alt="image">
            </li>
            <li class="card" type="28">
                <img src="img/28.png" alt="image">
            </li>
            <li class="card" type="29">
                <img src="img/29.png" alt="image">
            </li>

            <li class="card" type="29">
                <img src="img/29.png" alt="image">
            </li>
            <li class="card" type="30">
                <img src="img/30.png" alt="image">
            </li>
            <li class="card" type="30">
                <img src="img/30.png" alt="image">
            </li>-->
 <!--7行第61个开始************************************************************************************-->
            <!--<li class="card" type="26">
                <img src="img/26.png" alt="image">
            </li>
            <li class="card" type="26">
                <img src="img/26.png" alt="image">
            </li>
            <li class="card" type="27">
                <img src="img/27.png" alt="image">
            </li>
            <li class="card open show" type="27">
                <img src="img/27.png" alt="image">
            </li>
            <li class="card" type="28">
                <img src="img/28.png" alt="image">
            </li>
            <li class="card" type="28">
                <img src="img/28.png" alt="image">
            </li>
            <li class="card" type="29">
                <img src="img/29.png" alt="image">
            </li>

            <li class="card" type="29">
                <img src="img/29.png" alt="image">
            </li>
            <li class="card" type="30">
                <img src="img/30.png" alt="image">
            </li>
            <li class="card" type="30">
                <img src="img/30.png" alt="image">
            </li>-->
 <!--8行第71个开始************************************************************************************-->
            <!--<li class="card" type="31">
                <img src="img/31.png" alt="image">
            </li>
            <li class="card" type="31">
                <img src="img/31.png" alt="image">
            </li>
            <li class="card" type="32">
                <img src="img/32.png" alt="image">
            </li>
            <li class="card open show" type="32">
                <img src="img/32.png" alt="image">
            </li>
            <li class="card" type="33">
                <img src="img/33.png" alt="image">
            </li>
            <li class="card" type="33">
                <img src="img/33.png" alt="image">
            </li>
            <li class="card" type="34">
                <img src="img/34.png" alt="image">
            </li>

            <li class="card" type="34">
                <img src="img/34.png" alt="image">
            </li>
            <li class="card" type="35">
                <img src="img/35.png" alt="image">
            </li>
            <li class="card" type="35">
                <img src="img/35.png" alt="image">
            </li>-->


        </ul>


  <!--*************************************游戏结束提示弹窗*********************************-->
        <div id="popup1" class="overlay">
            <div class="popup">
                <h2>time is up！close the page</h2>
                <!--<a class="close" href=# >×</a>
                <div class="content-1">
                    Congratulations you're a winner 🎉🎉
                </div>
                <div class="content-2">
                    <p>You made <span id=finalMove> </span> moves </p>
                    <p>in <span id=totalTime> </span> </p>
                    <p>Rating:  <span id=starRating></span></p>
                </div>
                <button id="play-again"onclick="playAgain()">
                    Play again 😄</a>
                </button>-->
            </div>
        </div>

    </div>
    <script src="js/app.js"></script>
</body>
</html>
