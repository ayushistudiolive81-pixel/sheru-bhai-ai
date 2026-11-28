
<!DOCTYPE html>
<html lang="hi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Sheru AI Video Generator</title>
<style>
*{box-sizing:border-box}
body{
 margin:0;background:#100d20;color:white;
 font-family:Arial,sans-serif;padding:18px
}
header{text-align:center;padding:15px}
header h1{color:#b99aff;margin:5px}
.card{
 background:#211b36;padding:17px;
 border-radius:17px;margin:15px 0
}
label{display:block;margin:13px 0 7px}
textarea,select,input{
 width:100%;padding:13px;border:0;
 border-radius:10px;background:#342b4e;
 color:white;font-size:15px
}
textarea{height:100px;resize:vertical}
button{
 width:100%;padding:15px;border:0;
 border-radius:12px;background:#a987ff;
 color:#170e2b;font-weight:bold;
 font-size:16px;margin-top:15px
}
button:disabled{opacity:.5}
#preview{
 width:100%;background:#080710;
 border-radius:12px;margin-top:15px;
 display:block
}
#status{color:#c6b5ff;text-align:center}
small{color:#b8adce}
</style>
</head>
<body>

<header>
<h1>🦁 SHERU AI</h1>
<p>Free Video Creator Studio</p>
<small>Make your own creative videos</small>
</header>

<div class="card">
<h3>🎬 Create Your Video</h3>

<label>Video Prompt लिखो</label>
<textarea id="prompt"
placeholder="एक सफेद शेर लग्जरी कार में व्लॉग बना रहा है..."></textarea>

<label>अपनी फोटो अपलोड करो</label>
<input type="file" id="photo" accept="image/*">

<label>Video Duration</label>
<select id="duration">
<option value="5">5 Seconds</option>
<option value="10">10 Seconds</option>
<option value="15">15 Seconds</option>
</select>

<label>Video Format</label>
<select id="format">
<option value="portrait">9:16 YouTube Shorts</option>
<option value="landscape">16:9 YouTube Video</option>
</select>

<button id="generate" onclick="makeVideo()">
✨ CREATE VIDEO
</button>

<p id="status">अपनी फोटो और प्रॉम्प्ट चुनो।</p>
<canvas id="preview"></canvas>
<a id="download" style="display:none;color:#c5aaff"
download="Sheru-AI-Video.webm">
⬇ Download Your Video
</a>
</div>

<script>
let selectedImage=null;

document.getElementById("photo")
.addEventListener("change",function(e){
 const file=e.target.files[0];
 if(!file)return;
 const img=new Image();
 img.onload=()=>selectedImage=img;
 img.src=URL.createObjectURL(file);
});

async function makeVideo(){
 if(!selectedImage){
  alert("पहले एक फोटो अपलोड करो!");
  return;
 }

 const btn=document.getElementById("generate");
 const status=document.getElementById("status");
 const canvas=document.getElementById("preview");
 const ctx=canvas.getContext("2d");

 btn.disabled=true;
 status.textContent="वीडियो तैयार हो रहा है...";

 const portrait=document.getElementById("format").value==="portrait";
 canvas.width=portrait?720:1280;
 canvas.height=portrait?1280:720;

 const seconds=Number(document.getElementById("duration").value);
 const prompt=document.getElementById("prompt").value;

 const stream=canvas.captureStream(30);
 const mime=MediaRecorder.isTypeSupported("video/webm;codecs=vp9")
 ? "video/webm;codecs=vp9":"video/webm";

 const recorder=new MediaRecorder(stream,{mimeType:mime});
 const chunks=[];

 recorder.ondataavailable=e=>{
  if(e.data.size>0)chunks.push(e.data);
 };

 recorder.onstop=()=>{
  const blob=new Blob(chunks,{type:"video/webm"});
  const url=URL.createObjectURL(blob);
  const link=document.getElementById("download");
  link.href=url;
  link.style.display="block";
  status.textContent="वीडियो तैयार है! नीचे डाउनलोड करो।";
  btn.disabled=false;
  stream.getTracks().forEach(t=>t.stop());
 };

 recorder.start();

 const start=performance.now();
 const duration=seconds*1000;

 function draw(now){
  const progress=Math.min((now-start)/duration,1);
  const scale=1+progress*0.15;

  const w=canvas.width*scale;
  const h=canvas.height*scale;
  const x=(canvas.width-w)/2;
  const y=(canvas.height-h)/2;

  ctx.fillStyle="#100d20";
  ctx.fillRect(0,0,canvas.width,canvas.height);

  const ratio=Math.max(canvas.width/selectedImage.width,
                       canvas.height/selectedImage.height);

  const iw=selectedImage.width*ratio*scale;
  const ih=selectedImage.height*ratio*scale;

  ctx.drawImage(selectedImage,
   (canvas.width-iw)/2,
   (canvas.height-ih)/2,
   iw,ih);

  if(prompt){
   ctx.fillStyle="rgba(0,0,0,.65)";
   ctx.fillRect(0,canvas.height-150,
                canvas.width,150);
   ctx.fillStyle="white";
   ctx.font="bold 25px Arial";
   ctx.textAlign="center";
   ctx.fillText(prompt.substring(0,65),
                canvas.width/2,canvas.height-75);
  }

  if(progress<1){
   requestAnimationFrame(draw);
  }else{
   recorder.stop();
  }
 }

 requestAnimationFrame(draw);
}
</script>
</body>
</html>
