[_config.yml](https://github.com/user-attachments/files/36780812/_config.yml)
[Uploadin<img width="798" height="448" alt="16-cities" src="https://github.com/user-attachments/assets/c666f296-2c31-477a-b3b7-19cd50d9dec5" />[carpets-of-isfahan.md](https://github.com/user-attachments/files/36780815/carpets-of-isfahan.md)
<img width="1000" height="1460" alt="carpet" src="https://github.com/user-attachments/assets/a010771e-3947-4958-9ecd-2d57e559ada1" />
g _config.yml…]()<img width="880" height="636" alt="jama-masjid" src="https://github.com/user-attachments/assets/1737d6ab-77ef-413e-9e4d-a45f7e71875d" />[README.md](https://github.com/user-attachments/files/36780850/README.md)
<img width="632" height="830" alt="qutb-minar" src="https://github.com/user-attachments/assets/d2c0dff8-7896-4348-a60f-2c247dc98c77" />
<img width="335" height="598" alt="new-delhi-1931" src="https://github.com/user-attachments/assets/b533be1d-7e6e-4969-a4c6-8def3a27af45" />
<img width="335" height="598" alt="mehrauli" src="https://github.com/user-attachments/assets/dd1a0f61-4f82-4bdb-987c-4ec38653ed7d" />
<img width="798" height="448" alt="man-singh" src="https://github.com/user-attachments/assets/a0297cae-d19f-43e8-ba09-aee218d7c0e9" />
<img width="335" height="598" alt="lost-capitals" src="https://github.com/user-attachments/assets/ac60e9ea-ef5f-4785-9762-36f4213ee889" />
<img width="335" height="598" alt="lohravat" src="https://github.com/user-attachments/assets/6058bf67-f366-4901-a636-2790745fe323" />
<img width="394" height="698" alt="lahore-gate" src="https://github.com/user-attachments/assets/5d39a245-1e8f-462f-b628-1e066d137069" />
<img width="1008" height="756" alt="konark" src="https://github.com/user-attachments/assets/a0d568a9-74a7-4d92-a491-b8a157d7ae9f" />
<img width="335" height="598" alt="khalji" src="https://github.com/user-attachments/assets/31afc33f-13d7-44ee-a434-d6f85fcadefc" />[style.css](https://github.com/user-attachments/files/36780856/style.css)
<img width="798" height="448" alt="research-areas" src="https://github.com/user-attachments/assets/a78d7faa-6aa6-446b-8751-f7bdf0dac41d" />


[feed.xml](https://github.com/user-# The History Buzz website

**To add an essay:** open `write.html` on the live site, write, copy, and paste it into a new file here. Or tap **Add file → Create new file**, give it a name ending in `.md`, and start with:

    ---
    layout: essay
    title: "Your title"
    subtitle: "One line about it"
    author: "Your name"
    date: 2026-12-31
    image: taj-mahal.jpg
    caption: "Who made the picture, and where it is from"
    ---

    Your essay starts here. Leave an empty line between paragraphs.

- **Date:** always write it as year-month-day. The newest essay appears first.
- **Hide a draft:** add the line `published: false`.
- **Add a picture:** upload the file here first, then use its exact name.
- **Remove an essay:** delete its `.md` file.
- **Add a video:** in `index.html`, find `const V=[` and copy one line.
attachments/files/36780820/feed.xml)<img width="1142" height="774" alt="golden-temple" src="https://github.com/user-attachments/assets/91475f77-a038-4664-a478-19533d5a6e13" />[index.html](https://github.com/user-attachments/files/36780826/index.html)
<img width="1900" height="1218" alt="humayun" src="https://github.com/user-attachments/assets/f06e2130-a888-4eb5-9aaf-68acef60d350" />

<img width="335" height="598" alt="delhi-1847" src="https://github.com/user-attachments/assets/149dd95b-2005-4144-ae93-e589763e1bc9" />[essay.html](https://github.com/user-attachments/files/36780817/essay.html)<img width="896" height="644" alt="taj-mahal" src="https://github.com/user-attachments/assets/847d70f4-8508-4400-9a8f-a87eb0354617" />[write.html](https://github.com/user-attachments/files/36780861/write.html)
<img width="832" height="586" alt="thanjavur" src="https://github.com/user-attachments/assets/fe1bd1a2-5af8-4b6e-a848-d7f9e5ebbacd" />
<img width="1010" height="408" alt="team" src="https://github.com/user-attachments/assets/f73f5b1b-be87-4007-acc5-b476222a7528" />
---
layout: null
---
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Write an essay</title>
<meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="robots" content="noindex">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@500;600&family=EB+Garamond:ital,wght@0,400;0,500;1,400&family=Tiro+Devanagari+Hindi&display=swap">
<link rel="stylesheet" href="style.css">
<link rel="alternate" type="application/rss+xml" title="The History Buzz essays" href="feed.xml">
<style>
.wr{display:grid;grid-template-columns:minmax(0,1fr) minmax(0,1fr);gap:40px;align-items:start}label{display:block;margin-bottom:16px;font-size:17px;color:var(--soft)}input,textarea{display:block;width:100%;margin-top:4px;padding:11px 14px;border:1px solid var(--gold);background:#fffdf8;color:var(--ink);font:19px/1.5 "EB Garamond",Georgia,serif;border-radius:0}textarea{min-height:420px;resize:vertical}.pv{background:#fffdf8;border:1px solid var(--line);padding:26px}.pv .body{margin-top:20px;font-size:19px}.pv h1{font-size:38px}code{font:15px ui-monospace,Menlo,monospace;background:var(--sand);padding:1px 5px;overflow-wrap:anywhere}.help{margin:18px 0;color:var(--soft)}ol{padding-left:1.2em}
@media(max-width:820px){.wr{grid-template-columns:minmax(0,1fr)}}
</style>
</head>
<body>
<nav aria-label="Main"><div><a class="logo" href="index.html">The History Buzz</a></div></nav>
<main class="band"><div class="in"><div class="head"><h2>Write an essay</h2><p>For the team. Your draft stays in this browser until you publish it with the team’s GitHub account.</p></div>
<div class="wr"><form id="f">
<label>Title<input id="title" autocomplete="off"></label><label>One-line summary<input id="subtitle" autocomplete="off"></label><label>Author<input id="author" list="names"></label><datalist id="names"><option>Shivangi Malviya<option>Ankush<option>Goldy Raj Ekka<option>Vishwajeet</datalist>
<label>Date<input id="date" type="date"></label><label>Picture file name, if you have uploaded one (such as taj-mahal.jpg)<input id="image" autocomplete="off" autocapitalize="off"></label><label>Picture caption and source<input id="caption" autocomplete="off"></label>
<label>Essay<textarea id="text" placeholder="Leave an empty line between paragraphs."></textarea></label></form>
<div><div class="pv"><h1 id="pt">Your title</h1><p class="sub" id="ps"></p><div class="body" id="pb"></div></div>
<p class="help"><strong>Formatting:</strong> <code>## Heading</code>, <code>*italic*</code>, <code>**bold**</code>, <code>&gt; quotation</code>, <code>[link text](https://address)</code>. For a footnote, write <code>[^1]</code> in the text and <code>[^1]: your note</code> on its own line at the end.</p>
<ol><li>Copy the essay.</li><li>Open GitHub, paste it into the big box and tap Commit changes.</li><li>It appears on the site in a few minutes.</li></ol>
<div class="row"><button class="btn" id="cp">1. Copy essay</button><a class="btn o" id="gh" target="_blank" rel="noopener">2. Open GitHub</a></div><p class="help" id="st" role="status"></p></div></div></div></main>
<script>
{
const $=i=>document.getElementById(i),F=['title','subtitle','author','date','image','caption','text'],q=s=>JSON.stringify(s.replace(/\s+/g,' ').trim()),esc=s=>s.replace(/[&<>"]/g,c=>'&#'+c.charCodeAt(0)+';');
try{const d=JSON.parse(localStorage.hbDraft||'{}');F.forEach(k=>{if(d[k])$(k).value=d[k]})}catch(e){}
if(!$('date').value){const n=new Date();$('date').value=[n.getFullYear(),String(n.getMonth()+1).padStart(2,'0'),String(n.getDate()).padStart(2,'0')].join('-')}
const v=k=>$(k).value.trim(),slug=()=>(v('title').toLowerCase().normalize('NFKD').replace(/[^a-z0-9]+/g,'-').replace(/^-+|-+$/g,'').slice(0,60)||'essay-'+v('date'))+'.md';
const file=()=>['---','layout: essay','title: '+q(v('title')||'Untitled'),'subtitle: '+q(v('subtitle')),'author: '+q(v('author')||'The History Buzz'),'date: '+v('date'),...(v('image')?['image: '+q(v('image'))]:[]),...(v('caption')?['caption: '+q(v('caption'))]:[]),'---','',$('text').value.trim(),''].join('\n');
const inl=s=>esc(s).replace(/\[([^\]^]+)\]\((https?:[^)\s]+)\)/g,'<a href="$2">$1</a>').replace(/\[\^(\w+)\]/g,'<sup>$1</sup>').replace(/\*\*(.+?)\*\*/g,'<strong>$1</strong>').replace(/\*(.+?)\*/g,'<em>$1</em>');
const draw=()=>{$('pt').textContent=v('title')||'Your title';$('ps').textContent=v('subtitle');$('pb').innerHTML=$('text').value.split(/\n\s*\n/).filter(x=>x.trim()).map(x=>{x=x.trim();const h=x.match(/^(#{2,3}) (.*)/);return h?`<h${h[1].length}>${inl(h[2])}</h${h[1].length}>`:x[0]=='>'?`<blockquote>${inl(x.replace(/^> ?/gm,''))}</blockquote>`:`<p>${inl(x)}</p>`}).join('');
const host=location.hostname,user=host.split('.')[0],first=location.pathname.split('/').filter(Boolean),repo=first.length>1?first[0]:host;$('gh').href=host.endsWith('.github.io')?`https://github.com/${user}/${repo}/new/main?filename=${slug()}`:'https://github.com';
try{localStorage.hbDraft=JSON.stringify(Object.fromEntries(F.map(k=>[k,$(k).value])))}catch(e){}};
$('f').oninput=draw;$('f').onsubmit=e=>e.preventDefault();draw();
$('cp').onclick=()=>{if(!v('title')||!v('text')){$('st').textContent='Add a title and some text first.';return}navigator.clipboard.writeText(file()).then(()=>$('st').textContent='Copied. Save it on GitHub as '+slug(),()=>$('st').textContent='Your browser blocked copying. Select the text and copy it by hand.')};
}
</script>
</body>
</html>

<img width="708" height="504" alt="ellora" src="https://github.com/user-attachments/assets/f63a358f-c936-449a-9742-2e344d491e2c" />
