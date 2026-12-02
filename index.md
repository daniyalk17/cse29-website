# Welcome to my CSE 29 website!

This site is for **Lab 10**. Click below to learn about me.

[About me](aboutme.md)


<style>
.space { position: relative; width: 340px; height: 340px; margin: 30px auto; background: #05060f; border-radius: 20px; overflow: hidden; box-shadow: 0 0 30px #3b2a7a; }
.stars { position: absolute; inset: 0; background-image: radial-gradient(1.5px 1.5px at 20px 30px, #fff, transparent), radial-gradient(1px 1px at 90px 120px, #fff, transparent), radial-gradient(1.5px 1.5px at 160px 60px, #fff, transparent), radial-gradient(1px 1px at 230px 180px, #fff, transparent), radial-gradient(2px 2px at 60px 220px, #fff, transparent), radial-gradient(1px 1px at 200px 290px, #fff, transparent), radial-gradient(1.5px 1.5px at 300px 100px, #fff, transparent); background-size: 340px 340px; animation: twinkle 2s ease-in-out infinite alternate; }
.sun { position: absolute; top: 50%; left: 50%; width: 50px; height: 50px; margin: -25px 0 0 -25px; border-radius: 50%; background: radial-gradient(circle, #fff7a8, #ffb300 60%, #ff6f00); box-shadow: 0 0 40px #ffb300; }
.orbit { position: absolute; top: 50%; left: 50%; border: 1px dashed rgba(255,255,255,0.25); border-radius: 50%; animation: spin linear infinite; }
.o1 { width: 110px; height: 110px; margin: -55px 0 0 -55px; animation-duration: 4s; }
.o2 { width: 200px; height: 200px; margin: -100px 0 0 -100px; animation-duration: 9s; }
.o3 { width: 290px; height: 290px; margin: -145px 0 0 -145px; animation-duration: 16s; }
.planet { position: absolute; left: 50%; border-radius: 50%; }
.p1 { width: 10px; height: 10px; top: -5px; margin-left: -5px; background: #b0b0b0; }
.p2 { width: 16px; height: 16px; top: -8px; margin-left: -8px; background: radial-gradient(circle at 30% 30%, #7ec8ff, #1565c0); box-shadow: 0 0 8px #42a5f5; }
.p3 { width: 20px; height: 20px; top: -10px; margin-left: -10px; background: radial-gradient(circle at 30% 30%, #ff8a65, #b71c1c); box-shadow: 0 0 8px #ff5722; }
@keyframes spin { to { transform: rotate(360deg); } }
@keyframes twinkle { from { opacity: 0.3; } to { opacity: 1; } }
</style>
<div class="space">
  <div class="stars"></div>
  <div class="sun"></div>
  <div class="orbit o1"><div class="planet p1"></div></div>
  <div class="orbit o2"><div class="planet p2"></div></div>
  <div class="orbit o3"><div class="planet p3"></div></div>
</div>
