## r6-bible-quiz-game
revelation and Daniel


<!doctype html><html lang="en"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>R6 Bible Game</title>
<meta name="claude:search" content="A phone-friendly Bible quiz game on Daniel and Revelation. Players pick one of seven themed levels, study chapter cards, compare the two books and answer multiple-choice questions for stars.">
<style>
:root{color-scheme:light;--bg:#eef0f7;--card:#fff;--ink:#1b2047;--mute:#565c82;--gold:#8a5d00;--line:#c9cde2;--ok:#c8ecd2;--no:#f7d0d0}
@media(prefers-color-scheme:dark){:root:not([data-theme=light]){color-scheme:dark;--bg:#12163a;--card:#1d2252;--ink:#f1f0fb;--mute:#b4b8de;--gold:#f0bc55;--line:#3b4180;--ok:#1d5b39;--no:#6e2a37}}
:root[data-theme=dark]{color-scheme:dark;--bg:#12163a;--card:#1d2252;--ink:#f1f0fb;--mute:#b4b8de;--gold:#f0bc55;--line:#3b4180;--ok:#1d5b39;--no:#6e2a37}
:root{box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}*{box-sizing:inherit}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 system-ui,sans-serif}
main{max-width:520px;margin:auto;padding:16px}
h1,h2,h3{font-family:Marcellus,Georgia,serif;font-weight:400;margin:8px 0}h1{font-size:2rem}
button{display:block;width:100%;text-align:left;font:inherit;color:var(--ink);background:var(--card);border:1px solid var(--line);border-radius:10px;padding:12px;margin:8px 0;cursor:pointer}
button b{font-family:Marcellus,serif;font-weight:400;font-size:1.15rem}
small,p.m{color:var(--mute);display:block}.g{color:var(--gold)}
.card{background:var(--card);border-left:3px solid var(--gold);padding:10px 12px;margin:10px 0}
.ok{background:var(--ok)}.no{background:var(--no)}
.lamps{display:flex;justify-content:space-between;margin:12px 0;font-size:1.4rem;color:var(--gold)}.off{opacity:.25}
</style></head><body><main id="app"></main>
<script>
// Each chapter: [ref, title, "question|answer|wrong|wrong", ...]
const L=[
{n:"Churches and faithfulness",t:"Christ walks among His people and calls them to stay faithful in a hostile world.",
same:["A glorious figure with eyes like fire and a voice like thunder or many waters (Daniel 10, Revelation 1).","The seer falls as if dead and is strengthened: “Fear not.”","A test of ten days (Daniel 1:12, Revelation 2:10)."],
diff:["Daniel is an exile in Babylon; John is exiled on Patmos.","Daniel stands firm in a royal court; Revelation 2–3 addresses seven congregations."],
c:[["Revelation 1","The Son of Man","Where was John?|Patmos|Ephesus|Babylon","What do the seven lampstands stand for?|Seven churches|Seven angels|Seven spirits","What is in Christ’s right hand?|Seven stars|Seven seals|A sickle"],
["Revelation 2","Ephesus, Smyrna, Pergamos, Thyatira","Which church left its first love?|Ephesus|Smyrna|Thyatira","Which church is promised a crown of life?|Smyrna|Pergamos|Sardis","Who was the faithful martyr in Pergamos?|Antipas|Stephen|Balaam"],
["Revelation 3","Sardis, Philadelphia, Laodicea","Which church is lukewarm?|Laodicea|Sardis|Philadelphia","Which church has an open door set before it?|Philadelphia|Laodicea|Ephesus","Which church has a name that it lives but is dead?|Sardis|Smyrna|Thyatira"],
["Daniel 1","Faithful in Babylon","What was Daniel’s Babylonian name?|Belteshazzar|Belshazzar|Abednego","What did Daniel ask to eat?|Vegetables and water|The king’s meat|Bread and honey","Which king besieged Jerusalem?|Nebuchadnezzar|Cyrus|Darius"],
["Daniel 10","The man clothed in linen","By which river was Daniel?|Hiddekel (Tigris)|Ulai|Jordan","How long did Daniel mourn?|Three weeks|Forty days|Seven days","Which prince came to help?|Michael|Prince of Persia|Prince of Greece"]]},
{n:"The throne and the Lamb",t:"Heaven’s court: God reigns, and the Son receives authority.",
same:["A fiery throne and countless attendants (Daniel 7:9–10, Revelation 4–5).","Books or a scroll opened before the court.","The Son of Man (Daniel) and the Lamb (Revelation) receive dominion."],
diff:["Daniel sees the Ancient of Days giving judgment against beasts.","Revelation centres on who is worthy to open a sealed scroll."],
c:[["Revelation 4","The throne in heaven","How many elders sit around the throne?|24|12|7","What surrounds the throne?|A rainbow|A wall|A river of fire","How many living creatures are there?|Four|Two|Seven"],
["Revelation 5","The worthy Lamb","How many seals has the scroll?|Seven|Ten|Twelve","Who is called the Lion of Judah’s tribe and opens the scroll?|The Lamb|Michael|John","What are the golden bowls of incense?|Prayers of saints|Plagues|Tears"],
["Daniel 7","Four beasts and the Son of Man","What was the first beast like?|A lion|A bear|A leopard","How many horns had the fourth beast?|Ten|Seven|Four","Who sat in judgment?|The Ancient of Days|Darius|Gabriel"]]},
{n:"Seals and the sealed",t:"History’s troubles unfold while God marks and keeps His own.",
same:["Sealing language: vision sealed up (Daniel 9:24), servants sealed (Revelation 7).","Prayer and the cry “How long?” or for mercy.","War and desolation before final restoration."],
diff:["Daniel 9 gives a time prophecy of seventy weeks.","Revelation gives a series of seven seals and a great multitude from all nations."],
c:[["Revelation 6","Six seals","What colour is the first horse?|White|Red|Black","Who rides the pale horse?|Death|Famine|War","Where are the souls under the fifth seal?|Under the altar|In the sea|On Mount Zion"],
["Revelation 7","The 144,000 and the multitude","How many are sealed?|144,000|12,000|7,000","Where are they sealed?|Foreheads|Right hands|Garments","What does the great multitude hold?|Palms|Harps|Swords"],
["Daniel 9","Prayer and seventy weeks","Whose prophecy of 70 years did Daniel study?|Jeremiah|Isaiah|Ezekiel","Which angel came to Daniel?|Gabriel|Michael|Raphael","How many weeks are determined?|Seventy|Seven|Forty"]]},
{n:"Trumpets, horns and sealed books",t:"Warnings sound, powers rise, and God sets the time.",
same:["A figure swears by Him who lives for ever (Daniel 12:7, Revelation 10:5–6).","“Time, times and half a time” (Daniel 12:7, Revelation 12:14); 42 months (Revelation 11).","Horns as symbols of power."],
diff:["Daniel is told to seal the book; John takes an open little book and eats it.","Daniel 8 names Media, Persia and Greece; the trumpets name no empire."],
c:[["Revelation 8","Seventh seal, four trumpets","What follows the seventh seal?|Silence for half an hour|An earthquake only|A new song","What is the falling star called?|Wormwood|Apollyon|Lucifer"],
["Revelation 9","Locusts and horsemen","The angel of the pit is called?|Apollyon|Gabriel|Wormwood","From which river are four angels loosed?|Euphrates|Nile|Jordan"],
["Revelation 10","The little book","How did the little book taste in John’s mouth?|Sweet as honey|Salty|Like ashes","Where did the mighty angel stand?|Sea and land|Temple roof|Two mountains"],
["Revelation 11","Two witnesses","How long do the witnesses prophesy?|1,260 days|70 weeks|10 days","What appears in God’s temple?|Ark of His testament|A golden calf|A white horse"],
["Daniel 8","Ram and goat","What does the ram stand for?|Media and Persia|Greece|Babylon","What does the goat stand for?|Greece|Egypt|Persia"],
["Daniel 12","The time of the end","Who stands up for God’s people?|Michael|Gabriel|Cyrus","The wise shall shine like?|The firmament’s brightness|Fine gold|Lamps"]]},
{n:"Worship under pressure",t:"The dragon and beasts demand loyalty that belongs to God.",
same:["An image must be worshipped on pain of death (Daniel 3, Revelation 13).","Beasts combine lion, bear and leopard (Daniel 7, Revelation 13).","God’s people obey God above the state."],
diff:["Daniel’s friends and Daniel are rescued alive from fire and lions.","Revelation also honours those who die faithful (14:13)."],
c:[["Revelation 12","The woman and the dragon","What crowns the woman’s head?|Twelve stars|Seven lamps|Ten horns","Who fights the dragon in heaven?|Michael|John|Gabriel"],
["Revelation 13","Two beasts","What is the number of the beast?|666|144|1,260","From where does the first beast rise?|The sea|The earth|The sky"],
["Revelation 14","Three angels’ messages","Where does the Lamb stand?|Mount Zion|Mount Sinai|Patmos","The first angel says: fear God and…|Give glory to Him|Flee the city|Seal the book"],
["Daniel 3","The fiery furnace","Who refused to bow?|Shadrach, Meshach, Abednego|Daniel and Darius|The wise men","How much hotter was the furnace made?|Seven times|Three times|Ten times"],
["Daniel 6","The lions’ den","How often did Daniel pray daily?|Three times|Once|Seven times","Which king put Daniel in the den?|Darius|Cyrus|Belshazzar"]]},
{n:"Babylon falls",t:"God humbles pride and judges Babylon.",
same:["Babylon the great is boastful (Daniel 4:30, Revelation 18:7).","Judgment comes suddenly: one night, one hour.","Golden vessels or cups linked to defilement."],
diff:["Daniel’s Babylon is the historical city and its kings.","Revelation’s Babylon is a symbol of a corrupt world power; Nebuchadnezzar repents, she does not."],
c:[["Revelation 15","Song of Moses and the Lamb","The victors stand on a sea of…|Glass|Sand|Blood","How many angels carry the last plagues?|Seven|Four|Twelve"],
["Revelation 16","Seven bowls","Where are the kings gathered?|Armageddon|Babylon|Patmos","Which river dries up?|Euphrates|Tigris|Jordan"],
["Revelation 17","The woman on the beast","What colour is the beast she rides?|Scarlet|White|Black","The seven heads are seven…|Mountains|Churches|Stars"],
["Revelation 18","Babylon’s collapse","God’s call concerning Babylon is?|Come out of her|Rebuild her|Seal her","What is thrown into the sea as a sign?|A great millstone|A crown|A scroll"],
["Daniel 4","The king’s tree dream","What did the king eat when driven out?|Grass|Manna|Vegetables and bread","What did the dream show?|A great tree|A great image|A ram"],
["Daniel 5","Writing on the wall","Who held the feast?|Belshazzar|Belteshazzar|Darius","What was written?|MENE, MENE, TEKEL, UPHARSIN|Holy, holy, holy|It is done"]]},
{n:"The King and His kingdom",t:"Earthly kingdoms end; God’s kingdom stands for ever.",
same:["The stone fills the earth; the King of kings rules all (Daniel 2, Revelation 19).","Resurrection and books opened (Daniel 7 and 12, Revelation 20).","God’s kingdom never ends."],
diff:["Daniel traces successive kingdoms from his own day.","Revelation pictures the final city, New Jerusalem, with no temple."],
c:[["Revelation 19","The rider on the white horse","What is the rider called?|Faithful and True|Wormwood|Ancient of Days","What supper is celebrated?|Marriage of the Lamb|Passover|Feast of Weeks"],
["Revelation 20","The thousand years","How long is the dragon bound?|1,000 years|70 weeks|42 months","Before what throne are the dead judged?|Great white throne|Golden altar|Sea of glass"],
["Revelation 21","New Jerusalem","How many gates has the city?|Twelve|Seven|Four","What will God wipe away?|All tears|All stars|All books"],
["Revelation 22","River of life","What grows by the river?|Tree of life|Fig tree|Olive tree","“Surely I come…”|Quickly|At midnight|In secret"],
["Daniel 2","The great image","What was the image’s head made of?|Gold|Silver|Iron","What struck the image?|A stone cut without hands|Lightning|A goat’s horn"],
["Daniel 11","Kings of north and south","Which two kings are in conflict?|North and south|East and west|Saul and David","Those who know their God shall…|Be strong|Flee away|Be silent"]]}];
// Verse for each question, in chapter order
const V='9,20,16;4,10,13;16,8,1;7,12,1;4,2,13;4,3,6-8;1,5-7,8;4,7,9-10;2,8,9;4,3,9;2,21,24;1,10-11;11,14;9-10,2;3,19;20,21;1,3;1,7;18,1;1,7;16-18,19;10,16;2,1;16,12;3,9;4,21;33,10-11;1,25;11,7-9;2-3,11;12,4;2,20;32,34;40,32'.split(';');
let k=0;L.forEach(l=>l.c.forEach(c=>{const v=V[k++].split(',');for(let j=2;j<c.length;j++)c[j]+='|Read '+c[0]+':'+v[j-2]+'. |'}));
const parse=(c,s)=>{const p=s.split('|'),ref=p.splice(-2)[0];return{ch:c[0],q:p[0],a:p[1],w:p.slice(2),ref}};
const esc=t=>t.replace(/[&<>"]/g,x=>'&#'+x.charCodeAt(0)+';');
const $=document.getElementById('app'),mix=a=>a.map(x=>[Math.random(),x]).sort((a,b)=>a[0]-b[0]).map(x=>x[1]);
let best={};try{best=JSON.parse(localStorage.r6||'{}')||{}}catch(e){}
function show(h){$.innerHTML=h;scrollTo(0,0)}
function btn(h,f,p=$){const b=document.createElement('button');b.innerHTML=h;b.onclick=f;p.append(b);return b}
function home(){show('<h1>R6 Bible Game</h1><p class="m">Daniel and Revelation in seven levels. Score 80% to light a lamp.</p><div class="lamps">'+L.map((_,i)=>`<span class="${best[i]>=80?'':'off'}">🕯</span>`).join('')+'</div>');
L.forEach((l,i)=>btn(`<b>${i+1}. ${l.n}</b><small>${l.c.map(c=>c[0].replace('Revelation','Rev').replace('Daniel','Dan')).join(', ')}</small>`+(best[i]!=null?`<small class="g">Best ${best[i]}%</small>`:''),()=>level(i)))
btn('<b>1v1 or group challenge</b><small>Questions from all levels</small>',()=>setup(L.flatMap(l=>l.c),'All levels',home))}
function setup(chs,name,back){show(`<h2>Play together</h2><p>${name}. Pass the phone on each turn.</p><h3>Players or teams</h3>`);
let count=2,each=5;const box=document.createElement('div'),pool=chs.flatMap(c=>c.slice(2).map(s=>parse(c,s)));
const pick=(list,cur,label,set)=>{const d=document.createElement('div');d.style.cssText='display:flex;gap:6px';$.append(d);list.forEach(v=>{const b=btn(label(v),()=>{[...d.children].forEach(x=>x.className='');b.className='ok';set(v)},d);if(v==cur)b.className='ok'})};
const fields=()=>{const old=[...box.children].map(x=>x.value);box.innerHTML='';for(let j=0;j<count;j++){const x=document.createElement('input');x.value=old[j]||'Player '+(j+1);x.maxLength=20;x.setAttribute('aria-label','Name '+(j+1));x.style.cssText='width:100%;font:inherit;padding:10px;margin:4px 0;background:var(--card);color:var(--ink);border:1px solid var(--line);border-radius:10px';box.append(x)}};
pick([2,3,4,5,6],2,v=>v==2?'1v1':v,v=>{count=v;fields()});$.append(box);fields();
const h=document.createElement('h3');h.textContent='Questions each (up to)';$.append(h);pick([3,5,10],5,v=>v,v=>each=v);
btn('<b>Start game</b>',()=>match(pool,[...box.children].map((x,j)=>esc(x.value.trim()||'Player '+(j+1))),each,()=>setup(chs,name,back),back));btn('Back',back)}
function match(pool,names,each,again,back){const rounds=Math.min(each,Math.floor(pool.length/names.length)),qs=mix(pool).slice(0,rounds*names.length),pts=names.map(()=>0);let n=0;
(function turn(){if(n==qs.length){const top=Math.max(...pts),win=names.filter((_,j)=>pts[j]==top);
show(`<h2>${win.length>1?'Tie: '+win.join(' and '):win[0]+' wins'}</h2>`+names.map((m,j)=>[m,pts[j]]).sort((a,b)=>b[1]-a[1]).map(x=>`<div class="card">${x[0]}: ${x[1]} of ${rounds}</div>`).join(''));btn('<b>Play again</b>',again);btn('Back',back);return}
const p=n%names.length;show(`<h2>${names[p]}’s turn</h2><p>Question ${Math.floor(n/names.length)+1} of ${rounds}</p>`);
btn('<b>Show my question</b>',()=>ask(qs[n],names[p],ok=>{if(ok)pts[p]++;n++;turn()}));btn('<small>Quit game</small>',back)})()}
function ask(x,head,done,quit){show(`<small>${head}</small><h2>${x.q}</h2>`);let picked;
const bs=mix([x.a,...x.w]).map(o=>{const b=btn(o,()=>{if(picked)return;picked=1;if(o!=x.a)b.className='no';bs.find(y=>y.textContent==x.a).className='ok';const r=document.createElement('div');r.className='card';r.textContent=x.ref;$.append(r);btn('<b>Next</b>',()=>done(o==x.a))});return b});if(quit)btn('<small>Quit quiz</small>',quit)}
function level(i){const l=L[i];show(`<h2>${l.n}</h2><p>${l.t}</p>`);
btn('<b>Study chapters</b>',()=>study(i));btn('<b>Compare the two books</b>',()=>compare(i));btn('<b>Take the level quiz</b>',()=>quiz(i,l.c));btn('<b>Play 1v1 or in groups</b>',()=>setup(l.c,l.n,()=>level(i)));btn('All levels',home)}
function study(i){show('<h2>Study chapters</h2><p class="m">Say the answer, then tap to check. Then quiz that chapter.</p>');
L[i].c.forEach(c=>{const h=document.createElement('h3');h.textContent=c[0]+': '+c[1];$.append(h);
c.slice(2).forEach(s=>{const{q,a,ref}=parse(c,s);const b=btn(q,()=>b.innerHTML=q+`<small class="g">${a}</small><small>${ref}</small>`)});btn('<span class="g">Quiz this chapter</span>',()=>quiz(i,[c],1))});btn('Back to level',()=>level(i))}
function compare(i){const l=L[i],f=a=>a.map(x=>`<div class="card">${x}</div>`).join('');show(`<h2>${l.n}</h2><h3>Similarities</h3>${f(l.same)}<h3>Differences</h3>${f(l.diff)}<h3>Context</h3><div class="card">Daniel is set among Jewish exiles under Babylon and then Medo-Persia, from about 605 BC. Revelation is John’s letter to seven churches in Roman Asia (today western Turkey), traditionally dated about AD 95.</div>`);btn('Back to level',()=>level(i))}
function quiz(i,chs,one){const qs=mix(chs.flatMap(c=>c.slice(2).map(s=>parse(c,s))));let n=0,score=0;
(function next(){if(n==qs.length){const p=Math.round(score/qs.length*100);if(!one){best[i]=Math.max(best[i]||0,p);try{localStorage.r6=JSON.stringify(best)}catch(e){}}
show(`<h2>${score} of ${qs.length} correct</h2><p>${p>=80?'Well done. You have mastered this.':'Study the chapters and try again.'}</p>`);btn('Try again',()=>quiz(i,chs,one));btn('Back to level',()=>level(i));btn('All levels',home);return}
ask(qs[n],`${qs[n].ch}, question ${n+1} of ${qs.length}`,ok=>{if(ok)score++;n++;next()},()=>level(i))})()}
home();
</script></body></html>
