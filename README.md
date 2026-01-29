# uyanis-saatim
<!DOCTYPE html>
<html>
<body>
<h1>Uyandım saat: <span id="saat"></span></h1>
<button onclick="kalktım()">Kalktım</button>

<script>
function kalktım() {
  var şimdi = new Date();
  document.getElementById("saat").innerHTML = 
  şimdi.getHours() + ':' + (şimdi.getMinutes()<10?'0':'') + şimdi.getMinutes();
}
</script>
</body>
</html>
