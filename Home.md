# # Welcome to the liteminer.cc
<!DOCTYPE html>
<html lang="en" prefix="og: http://ogp.me/ns#">
<head>
<meta charset="utf-8">
<title>LiteMiner.cc - Invest like rich</title>
<link href="img/liteminer-favicon2.png" rel="shortcut icon" type="image/x-icon" />
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link rel="stylesheet" href="css/bootstrap.min.css">
<link rel="stylesheet" href="css/owl.carousel.css?s=200701270618">
<link rel="stylesheet" href="css/style.css?s=200701270618-2">
<script src="js/jquery.min.js"></script>
<script src="js/notify.js?s=21062018"></script>
<script src="https://www.google.com/recaptcha/api.js"></script>
<meta name="maValidation" content="47604a6984d19e08376e90ac487a8005" />
<meta property="og:title" content="LiteMiner.cc - Cloud mining Litecoin" />
<meta property="og:type" content="website" />
<meta property="og:url" content="https://liteminer.cc" />
<meta property="og:image" content="https://liteminer.cc/img/liteminer-favicon2.png" />
<script async src="https://www.googletagmanager.com/gtag/js?id=UA-113709182-3"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());

  gtag('config', 'UA-113709182-3');
</script>
</head>
<body>
<div class="topmenu">
<div class="container">
<ul>
<li><a href="/">Home</a></li>
<li><a href="/payouts.php">Stats</a></li>
<li><a href="/bonus.php">Contest</a></li>
<li><a href="/faq.php">FAQ</a></li>
<li><a href="/contacts.php">Contacts</a></li>
</ul>
<div class="clearfix"></div>
</div>
</div>
<div class="top-bar">
<div class="container">
The mining starts immediately. LiteMiner Free Version 2% per day forever.<br /><u>Only <b>LiteMiner.cc</b>, others projects we do not have!</u>
</div>
</div>
<a href="/" class="logo-block">
<span id='logo-change' class="logo"></span>
</a>
<div class="top-bg" id="header">
<div class="top-bg-dark"></div>
<div class="container">
<script>
document.onkeyup = function (e) {
	e = e || window.event;
	if (e.keyCode === 13) {
		go_enter();
	}
}
</script>
<script>

function go_reset_pin() {
		t = document.getElementById("go_res_address").value,
		p = document.getElementById("go_txid").value,
		e = "action=go_reset_pin&address=" + t + "&txid=" + p;
		
		$('#go_reset_pin').html('Wait...');
		$("#go_reset_pin").attr("disabled", !0);
	

setTimeout(function(){
	$.ajax({
		type: "POST",
		url: "/api.php",
		data: e
	})

	.done(function(t) {
		
		$('#go_reset_pin').html('Reset');
		$("#go_reset_pin").attr("disabled", false);
		$("#result").show();
		$("#result").html(t);

	})
}, 1000);

}

function go_reset() {
	$("#enter").hide();
	$("#reset_pin").show();
	$("#link_pin").hide();
	$("#link_enter").show();
}
function go_reset2() {
	$("#reset_pin").hide();
	$("#enter").show();
	$("#link_enter").hide();
	$("#link_pin").show();
}

</script>
<div class="input-mine">
<h1 id="result_res_pin">Reliable online wallet for Litecoin</h1>
<p>It's very easy: your mining equipment launches after registration. Once you have set up your account, you can start earning your first coins from our Litecoin cloud mining service!
<b><a style='cursor:pointer;' onclick='go_reset()' id='link_pin'>Reset PIN?</a>
<a style='cursor:pointer; display:none;' onclick='go_reset2()' id='link_enter'>Enter?</a></b>
</p>
<div id="enter">
<div id="en_one" class="col-md-9"><input type="text" title="34 characters" maxlength="34" id="go_address" placeholder="Your Litecoin Address" class="form-control"></div>
<div id="en_two" class="col-md-2" style="display:none;"><input type="text" title="5 characters" maxlength="5" id="go_pass" placeholder="PIN" class="form-control"></div>
<div class="col-md-3"><button class="but-hover" type="button" id="go_enter" onclick="go_enter()">Start mining</button></div>
</div>
<div id="reset_pin" style="display:none;">
<div id="en_one" class="col-md-5"><input type="text" title="34 characters" maxlength="34" id="go_res_address" placeholder="Your Litecoin Address" class="form-control"></div>
<div id="en_two" class="col-md-5"><input type="text" title="65 characters" maxlength="65" id="go_txid" placeholder="Any TXID deposit" class="form-control"></div>
<div class="col-md-2"><button class="but-hover" type="button" id="go_reset_pin" onclick="go_reset_pin()">Reset</button></div>
</div>
<div class="clearfix"></div>

<div id="result" style="display:none;"></div>
</div>
<div class="head-social">
<a href="https://twitter.com/invest_cc" target="_blank"><img src="img/ltc_twitter.png" alt="Twitter"></span></a>
<a href="https://t.me/invest_cc" target="_blank"><img src="img/ltc_telegram.png" alt="Telegram"></span></a>
</div>
</div>
</div>
<div class="serv-mine white-box">
<div class="container">
<div class="serv-mine-item">
<div class="serv-mine-img">
<img class="img-responsive center-block" src="img/base.png" style="height: 220px;" />
</div>
<div class="serv-mine-info">
<h2>LiteMiner Stats</h2>
<div class="row">
<div class="col-md-6">
Miner speed:
<span>0.001 LH/s</span>
</div>
<div class="col-md-6">
Daily percent:
<span>2 %</span>
</div>
</div>
<div class="row">
<div class="col-md-6">
Earning Rate:
<span>0.0000000139 &#321;/min</span>
</div>
<div class="col-md-6">
Daily profit:
<span>0.00002 &#321;</span>
</div>
</div>
</div>
<div class="clearfix"></div>
</div>
</div>
</div>
<div class="serv-price">
<div class="container">
<h2 id="plans">Find your LiteMiner</h2>
<div class="serv-price-small clearfix">
Cloud mining is greatly suited for novice miners who would like to try out mining and earning cryptocurrency; as well as seasoned miners who don't want the hassle or risks spent on home mining equipment maintenance.
</div>
<div class="slider">
<div id="owl-demo" class="owl-carousel">
<div class="item">
<div class="price-box">
<img class="img-responsive center-block" src="img/ltc1.png" style="width:140px; " alt="Version 1.0" />
<h3>LiteMiner v1.0</h3>
Price <b>0.01 &#321;</b><br />
<b>0.0004 &#321;</b> per day<br />
<b>4%</b> per day for <b>30</b> days<br />
ROI <b>120%</b><br />
Affiliate bonus <b>5%</b>
<button type="button" class="price-button lgb" onclick="go_deps(0.01)">Buy for 0.01 &#321;</button>
</div>
</div>
<div class="item">
<div class="price-box">
<img class="img-responsive center-block" src="img/ltc2.png" style="width:140px; " alt="Version 1.1" />
<h3>LiteMiner v1.1</h3>
Price <b>0.5 &#321;</b><br />
<b>0.021 &#321;</b> per day<br />
<b>4.2%</b> per day for <b>30</b> days<br />
ROI <b>126%</b><br />
Affiliate bonus <b>5%</b>
<button type="button" class="price-button lgb" onclick="go_deps(0.5)">Buy for 0.5 &#321;</button>
</div>
</div>
<div class="item">
<div class="price-box">
<img class="img-responsive center-block" src="img/ltc3.png" style="width:140px; " alt="Version 1.2" />
<h3>LiteMiner v1.2</h3>
Price <b>5 &#321;</b><br />
<b>0.22 &#321;</b> per day<br />
<b>4.4%</b> per day for <b>30</b> days<br />
ROI <b>132%</b><br />
Affiliate bonus <b>6%</b>
<button type="button" class="price-button lgb" onclick="go_deps(5)">Buy for 5 &#321;</button>
</div>
</div>
<div class="item">
<div class="price-box">
<img class="img-responsive center-block" src="img/ltc4.png" style="width:140px;" alt="Version 2.0" />
<h3>LiteMiner v1.3</h3>
Price <b>25 &#321;</b><br />
<b>1.15 &#321;</b> per day<br />
<b>4.6%</b> per day for <b>30</b> days<br />
ROI <b>138%</b><br />
Affiliate bonus <b>6%</b>
<button type="button" class="price-button lgb" onclick="go_deps(25)">Buy for 25 &#321;</button>
</div>
</div>
<div class="item">
<div class="price-box">
<img class="img-responsive center-block" src="img/ltc5.png" style="width:140px;" alt="Version 2.0" />
<h3>LiteMiner v1.4</h3>
Price <b>50 &#321;</b><br />
<b>2.4 &#321;</b> per day<br />
<b>4.8%</b> per day for <b>30</b> days<br />
ROI <b>144%</b><br />
Affiliate bonus <b>7%</b>
<button type="button" class="price-button lgb" onclick="go_deps(50)">Buy for 50 &#321;</button>
</div>
</div>
<div class="item">
<div class="price-box">
<img class="img-responsive center-block" src="img/ltc6.png" style="width:140px;" alt="Version 2.0" />
<h3>LiteMiner v2.0</h3>
Price <b>100 &#321;</b><br />
<b>5 &#321;</b> per day<br />
<b>5%</b> per day for <b>30</b> days<br />
ROI <b>150%</b><br />
 Affiliate bonus <b>8%</b>
<button type="button" class="price-button lgb" onclick="go_deps(100)">Buy for 100 &#321;</button>
</div>
</div>
</div>
</div>
</div>
</div>
<div class="modal-auth">
<div class="overlay"></div>
<div class="modal-dialog">
<div class="modal-header" id="modal-title">
Complete your Deposit
</div>
<div class="modal-cont">
<p id="pl_wait"><img src="/img/ajax-load.gif"><br />Please wait...</p>
<div id="result_dep" style="display:none;"></div>
</div>
<div class="modal-footer">
<span class="modal_close">Close</span>
</div>
</div>
</div>
<div class="mine-result">
<div class="container">
<div class="row">
<div class="col-md-9">
<h2>Our mining results</h2>
<div class="row">
<div class="col-md-4">
<span>+5%</span>
<div class="clearfix"></div>
The average daily profit
</div>
<div class="col-md-4">
<span>+150%</span>
<div class="clearfix"></div>
The average monthly profit
</div>
<div class="col-md-4">
<span>+1800%</span>
<div class="clearfix"></div>
The average profit per year
</div>
</div>
</div>
<div class="col-md-3">
<a href="/payouts.php" class="result-button">See payment proofs</a>
</div>
</div>
</div>
</div>
<div class="footer">
<div class="container">
© LiteMiner 2018.<br />
2018-07-16 19:43:37<br />0.03004694 sec<br />1531759417 </div>
</div>
<script src="js/bootstrap.min.js"></script>
<script src="js/owl.carousel.min.js"></script>
<script src="js/global.js?s=200701270618-3"></script>
</body>
</html>[doge](dogeminer.cc)
