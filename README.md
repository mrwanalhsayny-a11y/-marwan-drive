<!doctype html>
<html lang="ar" dir="rtl"><head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>مروان درايف - سيارة ظاهرة</title>
<link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css">
<style>
*{box-sizing:border-box}html,body{margin:0;height:100%;overflow:hidden;background:#14251e;color:white;font-family:system-ui,Arial}
#app{height:100dvh;display:flex;flex-direction:column;max-width:950px;margin:auto}header{background:#20382e;padding:9px 12px;display:flex;justify-content:space-between;align-items:center}h1{font-size:17px;margin:0}#info{font-size:12px}
#stage{position:relative;flex:1;min-height:0}#map{position:absolute;inset:0}#carCanvas{position:absolute;inset:0;width:100%;height:100%;z-index:500;pointer-events:none}
#hud{position:absolute;z-index:600;top:8px;right:8px;background:#10251eeb;padding:7px 9px;border-radius:10px;font-size:12px;line-height:1.6;pointer-events:none}
#views,#garage{display:flex;gap:6px;padding:7px;background:#20382e;overflow-x:auto}.choice{flex:1;min-width:85px;border:2px solid transparent;border-radius:9px;padding:8px 4px;background:#e8eee8;color:#1c3026;font-weight:700;font-size:12px}.choice.active{background:#ffe99b;border-color:#ffcf42}
#garage{background:#182d24}.carChoice{min-width:90px}.carChoice span{display:block;font-size:21px}
#controls{display:flex;justify-content:space-between;align-items:center;padding:8px 15px;background:#172a22}.pad{display:flex;gap:9px}.ctrl{width:55px;height:48px;border:0;border-radius:13px;background:#f3f3e9;color:#173126;font-size:22px;font-weight:bold;touch-action:none}#gas{background:#c8efcb}#brake{background:#f4d2c7}
#note{text-align:center;font-size:10px;background:#172a22;color:#dce9df;padding:5px}
</style></head><body><div id="app">
<header><h1>🚘 مروان درايف</h1><div id="info">السرعة: 0 كم/س</div></header>
<div id="stage"><div id="map"></div><canvas id="carCanvas"></canvas><div id="hud"><b id="carName">السيارة: داسيا</b><br><span id="viewName">الكاميرا: من الخارج</span><br>وجدة<br><span style="color:#bde7c6">🚦 إشارات • 🚶 مشاة • 🚘 حركة مرور</span></div></div>
<div id="views"><button class="choice active" data-view="outside">🎥 من الخارج</button><button class="choice" data-view="roof">📷 فوق السيارة</button><button class="choice" data-view="inside">🪟 من الداخل</button></div>
<div id="garage">
<button class="choice carChoice active" data-car="dacia"><span>🚐</span>داسيا</button><button class="choice carChoice" data-car="mercedes"><span>🚘</span>مرسيدس</button><button class="choice carChoice" data-car="bmw"><span>🚗</span>BMW</button><button class="choice carChoice" data-car="clio"><span>🚕</span>كليو</button><button class="choice carChoice" data-car="peugeot"><span>🚙</span>بيجو</button></div>
<div id="controls"><div class="pad"><button class="ctrl" id="left">◀</button><button class="ctrl" id="right">▶</button></div><div class="pad"><button class="ctrl" id="brake">▼</button><button class="ctrl" id="gas">▲</button></div></div>
<div id="note">سيارات ومشاة وإشارات مرور بحركة تجريبية قرب وجدة • الخريطة تحتاج الإنترنت</div></div>
<script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
<script>
(()=>{const $=id=>document.getElementById(id),stage=$('stage'),cv=$('carCanvas'),ctx=cv.getContext('2d');
let map=null,lat=34.6814,lng=-1.9086,heading=0,speed=0,view='outside',kind='dacia',last=performance.now();const keys={}; 
const trafficSpecs = [
 {icon:'🚕', color:'#f4c542', path:[[34.6821,-1.9110],[34.6817,-1.9099],[34.6812,-1.9087],[34.6808,-1.9074],[34.6805,-1.9064]]},
 {icon:'🚙', color:'#d9e1e8', path:[[34.6798,-1.9120],[34.6805,-1.9108],[34.6811,-1.9097],[34.6817,-1.9085],[34.6823,-1.9074]]},
 {icon:'🚗', color:'#c93c3c', path:[[34.6830,-1.9069],[34.6822,-1.9078],[34.6815,-1.9088],[34.6808,-1.9098],[34.6801,-1.9107]]},
 {icon:'🚐', color:'#3989c9', path:[[34.6799,-1.9068],[34.6806,-1.9078],[34.6813,-1.9088],[34.6820,-1.9097],[34.6826,-1.9105]]},
 {icon:'🚘', color:'#30343b', path:[[34.6832,-1.9110],[34.6825,-1.9100],[34.6818,-1.9090],[34.6811,-1.9080],[34.6804,-1.9070]]},
 {icon:'🚗', color:'#c83238', path:[[34.6797,-1.9090],[34.6803,-1.9098],[34.6809,-1.9106],[34.6815,-1.9114],[34.6821,-1.9120]]},
 {icon:'🚕', color:'#f4c542', path:[[34.6828,-1.9059],[34.6822,-1.9068],[34.6816,-1.9077],[34.6810,-1.9086],[34.6804,-1.9095]]},
 {icon:'🚙', color:'#e8e8e8', path:[[34.6800,-1.9130],[34.6807,-1.9122],[34.6814,-1.9114],[34.6821,-1.9106],[34.6828,-1.9098]]}
];
const pedestrianSpecs = [
 [[34.6827,-1.9107],[34.6822,-1.9101],[34.6817,-1.9095],[34.6812,-1.9089]],
 [[34.6800,-1.9118],[34.6805,-1.9112],[34.6810,-1.9106],[34.6815,-1.9100]],
 [[34.6830,-1.9070],[34.6825,-1.9075],[34.6820,-1.9080],[34.6815,-1.9085]],
 [[34.6798,-1.9074],[34.6803,-1.9080],[34.6808,-1.9086],[34.6813,-1.9092]]
];
const pedestrians=[];
const signals=[];

const traffic=[];

if(window.L){
 map=L.map('map').setView([lat,lng],16);
 L.tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png',{maxZoom:19,attribution:'© OpenStreetMap'}).addTo(map);
 const makeIcon=(emoji)=>L.divIcon({className:'traffic-marker',html:'<span style="font-size:25px;filter:drop-shadow(0 2px 2px #333)">'+emoji+'</span>',iconSize:[30,30],iconAnchor:[15,15]});
 trafficSpecs.forEach((spec,i)=>{
   const marker=L.marker(spec.path[0],{icon:makeIcon(spec.icon),interactive:false}).addTo(map);
   traffic.push({marker,path:spec.path,segment:0,progress:i*.13,dir:1,speed:.000025+i*.000004});
 });
 const pedestrianIcon=L.divIcon({className:'pedestrian-marker',html:'<span style="font-size:19px;filter:drop-shadow(0 1px 2px #222)">🚶</span>',iconSize:[22,24],iconAnchor:[11,12]});
 pedestrianSpecs.forEach((path,i)=>{
   const marker=L.marker(path[0],{icon:pedestrianIcon,interactive:false,zIndexOffset:300}).addTo(map);
   pedestrians.push({marker,path,segment:0,progress:i*.23,speed:.000012+i*.000002});
 });
 const signalIcon=(state)=>L.divIcon({className:'signal-marker',html:`<span style="display:inline-block;background:#202020;border:2px solid #aaa;border-radius:8px;padding:3px 5px;font-size:13px;box-shadow:0 1px 4px #333">${state==='red'?'🔴':state==='yellow'?'🟡':'🟢'}</span>`,iconSize:[28,30],iconAnchor:[14,15]});
 [[34.6817,-1.9091],[34.6807,-1.9079],[34.6824,-1.9110]].forEach((pos,i)=>{
   const marker=L.marker(pos,{icon:signalIcon('red'),interactive:false,zIndexOffset:500}).addTo(map);
   signals.push({marker,signalIcon,offset:i*1500});
 });
}
const colors={dacia:'#258bd0',mercedes:'#30343b',bmw:'#c5d1dc',clio:'#c83238',peugeot:'#ecece7'};
function resize(){const r=stage.getBoundingClientRect(),d=Math.min(devicePixelRatio||1,2);cv.width=r.width*d;cv.height=r.height*d;ctx.setTransform(d,0,0,d,0,0);draw()}new ResizeObserver(resize).observe(stage);
function polygon(points,fill,stroke){ctx.beginPath();points.forEach((p,i)=>i?ctx.lineTo(p[0],p[1]):ctx.moveTo(p[0],p[1]));ctx.closePath();ctx.fillStyle=fill;ctx.fill();if(stroke){ctx.strokeStyle=stroke;ctx.lineWidth=1.5;ctx.stroke()}}
function wheel(x,y,rx,ry){ctx.fillStyle='#101418';ctx.beginPath();ctx.ellipse(x,y,rx,ry,0,0,Math.PI*2);ctx.fill();ctx.fillStyle='#aeb8c0';ctx.beginPath();ctx.ellipse(x,y,rx*.48,ry*.48,0,0,Math.PI*2);ctx.fill()}
function draw(){const w=stage.clientWidth,h=stage.clientHeight;if(!w||!h)return;ctx.clearRect(0,0,w,h);
if(view==='inside'){// simple windshield and dashboard perspective
 ctx.fillStyle='rgba(31,45,49,.92)';ctx.beginPath();ctx.moveTo(0,h);ctx.lineTo(0,h*.72);ctx.lineTo(w*.2,h*.48);ctx.lineTo(w*.8,h*.48);ctx.lineTo(w,h*.72);ctx.lineTo(w,h);ctx.fill();
 ctx.strokeStyle='#11191b';ctx.lineWidth=13;ctx.beginPath();ctx.moveTo(0,h*.7);ctx.lineTo(w*.2,h*.45);ctx.lineTo(w*.8,h*.45);ctx.lineTo(w,h*.7);ctx.stroke();
 ctx.fillStyle='#141a1c';ctx.fillRect(0,h*.86,w,h*.14);
 ctx.strokeStyle='#0b1012';ctx.lineWidth=12;ctx.beginPath();ctx.arc(w/2,h*.93,42,Math.PI,Math.PI*2);ctx.stroke();
}else{
 const cx=w/2,cy=h*.55,scale=view==='roof'?.78:1.0,ang=heading*Math.PI/180;
 ctx.save();ctx.translate(cx,cy);ctx.rotate(view==='roof'?0:-ang*.12);ctx.scale(scale,scale);
 // soft ground shadow
 ctx.fillStyle='rgba(0,0,0,.28)';ctx.beginPath();ctx.ellipse(3,14,72,112,0,0,Math.PI*2);ctx.fill();
 // wheels first
 wheel(-48,-49,13,25);wheel(48,-49,13,25);wheel(-48,53,13,25);wheel(48,53,13,25);
 const col=colors[kind];
 // body silhouette
 polygon([[-42,-106],[34,-106],[54,-78],[59,62],[42,103],[-42,103],[-59,62],[-54,-78]],col,'#172027');
 // bonnet and trunk highlights
 polygon([[-39,-93],[37,-93],[48,-57],[-48,-57]],col,'rgba(255,255,255,.45)');
 // windshield / roof glass
 polygon([[-37,-48],[37,-48],[31,40],[-31,40]],'#9fd2e3','#25363d');
 polygon([[-31,-43],[31,-43],[25,-5],[-25,-5]],'#d5eef5','rgba(255,255,255,.5)');
 // rear glass
 polygon([[-31,47],[31,47],[38,76],[-38,76]],'#6d9aaa','#25363d');
 // bumpers and lights
 polygon([[-37,-103],[37,-103],[34,-95],[-34,-95]],'#252b30');
 ctx.fillStyle='#fff0a6';ctx.fillRect(-43,-91,18,8);ctx.fillRect(25,-91,18,8);
 ctx.fillStyle='#ff4545';ctx.fillRect(-42,87,17,7);ctx.fillRect(25,87,17,7);
 // side mirrors
 ctx.fillStyle=col;ctx.fillRect(-65,-54,13,22);ctx.fillRect(52,-54,13,22);
 ctx.restore();
}
}
function setView(v){view=v;document.querySelectorAll('[data-view]').forEach(b=>b.classList.toggle('active',b.dataset.view===v));$('viewName').textContent=v==='inside'?'الكاميرا: من مقعد السائق':v==='roof'?'الكاميرا: فوق السيارة':'الكاميرا: من الخارج';draw()}
document.querySelectorAll('[data-view]').forEach(b=>b.onclick=()=>setView(b.dataset.view));
document.querySelectorAll('[data-car]').forEach(b=>b.onclick=()=>{document.querySelectorAll('[data-car]').forEach(x=>x.classList.remove('active'));b.classList.add('active');kind=b.dataset.car;$('carName').textContent='السيارة: '+({dacia:'داسيا',mercedes:'مرسيدس',bmw:'BMW',clio:'كليو',peugeot:'بيجو'}[kind]);draw()});
function bind(id,k){let b=$(id);b.addEventListener('pointerdown',e=>{e.preventDefault();keys[k]=true});['pointerup','pointercancel','pointerleave'].forEach(ev=>b.addEventListener(ev,()=>keys[k]=false))}
bind('left','left');bind('right','right');bind('gas','gas');bind('brake','brake');
function advanceMarker(item,dt){
 item.progress += item.speed*dt*60;
 while(item.progress>=1){item.progress-=1;item.segment=(item.segment+1)%(item.path.length-1);}
 const a=item.path[item.segment],b=item.path[item.segment+1];
 item.marker.setLatLng([a[0]+(b[0]-a[0])*item.progress,a[1]+(b[1]-a[1])*item.progress]);
}
function moveTraffic(dt,now){
 traffic.forEach(t=>advanceMarker(t,dt));
 pedestrians.forEach(p=>advanceMarker(p,dt));
 signals.forEach(s=>{
   const phase=Math.floor((now+s.offset)/3500)%3;
   s.marker.setIcon(s.signalIcon(phase===0?'red':phase===1?'green':'yellow'));
 });
}
function loop(now){let dt=Math.min((now-last)/1000,.05);last=now;moveTraffic(dt,now);if(keys.gas)speed=Math.min(60,speed+25*dt);else speed=Math.max(0,speed-5*dt);if(keys.brake)speed=Math.max(0,speed-35*dt);if(keys.left)heading-=1.5*dt*(.5+speed/30);if(keys.right)heading+=1.5*dt*(.5+speed/30);
let d=speed*dt/111000;lat+=Math.cos(heading)*d;lng+=Math.sin(heading)*d/Math.cos(lat*Math.PI/180);if(map)map.setView([lat,lng],16,{animate:false});$('info').textContent='السرعة: '+Math.round(speed)+' كم/س';draw();requestAnimationFrame(loop)}
resize();requestAnimationFrame(loop);
})();
</script></body></html>
