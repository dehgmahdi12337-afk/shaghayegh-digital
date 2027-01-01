<template>
<div class="desktop-site">
  <Hero />
  <Services />
  <About />
  <Gallery />
  <OrderFlow />
  <Contact />
  <Footer />
</div>
</template>

<script setup>
import { onMounted } from 'vue'
import Hero from './Hero.vue'
import Services from './Services.vue'
import About from './About.vue'
import Gallery from './Gallery.vue'
import OrderFlow from './OrderFlow.vue'
import Contact from './Contact.vue'
import Footer from './Footer.vue'

onMounted(() => {
const reduce=matchMedia('(prefers-reduced-motion: reduce)').matches;
const io=new IntersectionObserver(es=>es.forEach(e=>{if(e.isIntersecting){e.target.classList.add('in');io.unobserve(e.target)}}),{threshold:.14});
document.querySelectorAll('.desktop-site [data-r]').forEach(el=>io.observe(el));
const P=[...document.querySelectorAll('.desktop-site [data-p]')],pin=document.querySelector('.desktop-site #about'),
sts=[...document.querySelectorAll('.st')],rail=[...document.querySelectorAll('#rail span')],bar=document.querySelector('#rail b');
let cur=-1,tick=false;
function frame(){
  tick=false;
  if(!reduce&&innerWidth>1000)P.forEach(el=>{const r=el.getBoundingClientRect(),c=r.top+r.height/2-innerHeight/2;if(Math.abs(c)<innerHeight*1.4)el.style.translate='0 '+(c*parseFloat(el.dataset.p)).toFixed(1)+'px'});
  const r=pin.getBoundingClientRect(),p=Math.min(.999,Math.max(0,-r.top/(r.height-innerHeight))),i=Math.floor(p*sts.length);
  if(i!==cur){cur=i;sts.forEach((s,k)=>{s.classList.toggle('on',k===i);s.classList.toggle('past',k<i)});rail.forEach((s,k)=>s.classList.toggle('on',k===i));bar.style.setProperty('--h',((i+1)/sts.length*100)+'%')}
}
addEventListener('scroll',()=>{if(!tick){tick=true;requestAnimationFrame(frame)}},{passive:true});addEventListener('resize',frame);frame();
/* messengers and send sheet */
const M=[['ایتا','https://eitaa.com/Shaghayegh_Dip','eitaa'],['تلگرام','https://t.me/shaghayegh_taft','telegram'],['بله','https://ble.ir/shaghayegh_dip','bale'],['روبیکا','https://rubika.ir/Rubika_Shaghayegh_Dip','rubika'],['اینستاگرام','https://www.instagram.com/shaghayegh_dip','instagram']];
document.querySelectorAll('.desktop-site .fill').forEach(c=>c.innerHTML=M.map(m=>`<a href="${m[1]}" target="_blank" rel="noopener" aria-label="${m[0]}"><img src="/assets/img/icon-${m[2]}.webp" alt="${m[0]}" loading="lazy" decoding="async" onerror="this.remove()"></a>`).join(''));
const so=v=>document.body.classList.toggle('so',v);
document.querySelectorAll('[data-send]').forEach(b=>b.addEventListener('click',e=>{if(innerWidth<=1000){e.preventDefault();so(true)}}));
addEventListener('keydown',e=>{if(e.key==='Escape')so(false)});
})
</script>
