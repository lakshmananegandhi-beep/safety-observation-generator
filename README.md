<!DOCTYPE html>
<html>
<head><meta name="viewport" content="width=device-width, initial-scale=1">
<title>Safety Observation Generator</title></head>
<body style="font-family:Arial;padding:20px;max-width:600px;margin:auto">
<h2>Positive Safety Observation Generator</h2>
<label>Project:</label><br><input id="p" value="CICPA Building" style="width:100%"><br><br>
<label>Location:</label><br><input id="l" placeholder="Roof - G-01" style="width:100%"><br><br>
<label>Category:</label><br>
<select id="c" style="width:100%">
<option>Good Housekeeping</option><option>Work at Height</option>
<option>Material Storage</option><option>Scaffold Safety</option>
<option>Opening Protection</option><option>Signage & Barricading</option>
</select><br><br>
<label>Positive Points (one per line):</label><br>
<textarea id="o" rows="5" style="width:100%" placeholder="Area clean and clear&#10;Proper signage displayed"></textarea><br><br>
<button onclick="gen()" style="width:100%;padding:12px">Generate Report</button>
<pre id="out" style="white-space:pre-wrap;background:#f4f4f4;padding:15px"></pre>
<script>
function gen(){
let points=document.getElementById('o').value.split('\n').map((x,i)=>(i+1)+'. '+x).join('\n');
document.getElementById('out').innerText=
POSITIVE SAFETY OBSERVATION\n\nProject: ${p.value}\nLocation: ${l.value}\nCategory: ${c.value}\nType: Positive Observation / Good Practice\n\nPositive Points Noted:\n${points}\n\nAppreciation: Well done to the team for maintaining good safety standards. Keep it up!\n\nAction Required: No corrective action. Continue same standard.;
}
</script>
</body>
</html>
