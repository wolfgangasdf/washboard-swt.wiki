Welcome to the washboard-swt wiki!

# URLs for web widgets

* https://apod.nasa.gov/apod/astropix.html
* google tasks: https://tasks.google.com/embed/?origin=https://calendar.google.com&fullWidth=1

# Local widgets:

## weatherwidget.io
### index.html:
```
<html>
<head>
<script>
!function(d,s,id){var js,fjs=d.getElementsByTagName(s)[0];if(!d.getElementById(id)){js=d.createElement(s);js.id=id;js.src='https://weatherwidget.io/js/widget.min.js';fjs.parentNode.insertBefore(js,fjs);}}(document,'script','weatherwidget-io-js');
</script>
</head>
<body>
<a class="weatherwidget-io" href="https://forecast7.com/en/52d164d50/leiden/" data-label_1="LEIDEN" data-label_2="WEATHER" data-theme="original" >LEIDEN WEATHER</a>
</body>
</html>
```

## KNMI weer
### index.html:
```

<html>

<head>
<style type="text/css">
#dropd {
	font-family: Verdana, Geneva, sans-serif;
	font-size: 7vh;
	height: 10%;
	width: 100%;
}
/*
TODO
crop image http://stackoverflow.com/questions/493296/css-display-an-image-resized-and-cropped
show position on image!
*/
</style>
</head>

<body>
<nav> 

  <select name="dropd" id="dropd" onChange="document.getElementById('preview').src = this.value"> 
    <option value="https://cdn.knmi.nl/knmi/map/page/weer/actueel-weer/neerslagradar/WWWRADAR_loop.gif">regen</option> 
    <option value="https://weerdata.weerslag.nl/image/1.0/?size=ani-8-SatellietBuienRadar-550x550&type=Freecontent">sat</option> 
  </select> 
<img width="100%" height="auto" id="preview" src="https://cdn.knmi.nl/knmi/map/page/weer/actueel-weer/neerslagradar/WWWRADAR_loop.gif">

</nav>

</body>

</html>
```