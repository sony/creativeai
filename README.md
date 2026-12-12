<head>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/4.7.0/css/font-awesome.min.css">
<link rel="stylesheet" href="local.css">
<script src="script.js" defer></script>
</head>

<div class="bk_container">
	<div class="bk_item"><a href="#sec_dgm">Deep Generative Modeling</a></div>
	<div class="bk_item"><a href="#sec_nlp">Multimodal NLP</a></div>
	<div class="bk_item"><a href="#sec_mt">Music Technologies</a></div>
	<div class="bk_item"><a href="#sec_ct">Cinematic Technologies</a></div>
	<div class="bk_item"><a href="#sec_challenges">Hosted Challenges</a></div>
</div>


<a name="sec_dgm"></a>
<section class="category" data-category="sec_dgm">
<h2 class="cat_header"><span class="cat_title">Deep Generative Modeling</span></h2>
<div class="cat_body">

<div class="trow">
{% for paper in site.data.dgm %}
{% include tile.html paper=paper %}
{% endfor %}
	<div class="tile" style="background-color: white;"></div>
	<div class="tile" style="background-color: white;"></div>
</div>
</div>
<button class="cat_toggle" aria-label="Toggle category">
  <span class="cat_toggle_text"></span>
  <span class="cat_toggle_icon">▼</span>
</button>
</section>

<a name="sec_nlp"></a>
<section class="category" data-category="sec_nlp">
<h2 class="cat_header"><span class="cat_title">Multimodal NLP</span></h2>
<div class="cat_body">

<div class="trow">
{% for paper in site.data.nlp %}
{% include tile.html paper=paper %}
{% endfor %}
	<div class="tile" style="background-color: white;"></div>
	<div class="tile" style="background-color: white;"></div>
</div>
</div>
<button class="cat_toggle" aria-label="Toggle category">
  <span class="cat_toggle_text"></span>
  <span class="cat_toggle_icon">▼</span>
</button>
</section>

<a name="sec_mt"></a>
<section class="category" data-category="sec_mt">
<h2 class="cat_header"><span class="cat_title">Music Technologies</span></h2>
<div class="cat_body">

<div class="trow">
{% for paper in site.data.mt %}
{% include tile.html paper=paper %}
{% endfor %}
	<div class="tile" style="background-color: white;"></div>
	<div class="tile" style="background-color: white;"></div>
</div>
</div>
<button class="cat_toggle" aria-label="Toggle category">
  <span class="cat_toggle_text"></span>
  <span class="cat_toggle_icon">▼</span>
</button>
</section>

<a name="sec_ct"></a>
<section class="category" data-category="sec_ct">
<h2 class="cat_header"><span class="cat_title">Cinematic Technologies</span></h2>
<div class="cat_body">

<div class="trow">
{% for paper in site.data.ct %}
{% include tile.html paper=paper %}
{% endfor %}
	<div class="tile" style="background-color: white;"></div>
	<div class="tile" style="background-color: white;"></div>
</div>
</div>
<button class="cat_toggle" aria-label="Toggle category">
  <span class="cat_toggle_text"></span>
  <span class="cat_toggle_icon">▼</span>
</button>
</section>

<a name="sec_challenges"></a>
<section class="category" data-category="sec_challenges">
<h2 class="cat_header"><span class="cat_title">Hosted Challenges</span></h2>
<div class="cat_body">

<div class="trow">
{% for paper in site.data.challenges %}
{% include tile.html paper=paper %}
{% endfor %}
	<div class="tile" style="background-color: white;"></div>
	<div class="tile" style="background-color: white;"></div>
</div>
</div>
<button class="cat_toggle" aria-label="Toggle category">
  <span class="cat_toggle_text"></span>
  <span class="cat_toggle_icon">▼</span>
</button>
</section>


### Contact
<h5 style="text-align: left;"> Yuki Mitsufuji (yuhki.mitsufuji@sony.com) </h5>
