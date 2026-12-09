
*{box-sizing:border-box;margin:0;padding:0}
:root{--bg:#0b0b0d;--panel:#151519;--panel2:#202027;
--red:#ff303b;--text:#fff;--muted:#a1a1aa}
body{font-family:Arial,sans-serif;background:var(--bg);color:var(--text)}
header{
height:70px;background:rgba(17,17,20,.97);
display:flex;align-items:center;justify-content:space-between;
padding:0 22px;gap:20px;position:sticky;top:0;z-index:20;
border-bottom:1px solid #29292f
}
.logo{font-size:23px;font-weight:900;color:var(--red);letter-spacing:-1px}
.logo span{color:white}
.search{display:flex;flex:1;max-width:600px}
.search input{background:#222228;border:1px solid #38383f;
padding:13px 18px;color:white;border-radius:30px 0 0 30px;
width:100%;outline:none}
.search button{background:#303038;color:white;border:0;
padding:0 22px;border-radius:0 30px 30px 0;font-size:18px}
.topbtn{background:var(--red);color:white;border:0;
border-radius:25px;padding:12px 18px;font-weight:bold}
.layout{display:flex}
aside{width:230px;background:#111114;position:fixed;
top:70px;bottom:0;left:0;padding:20px 12px;
overflow:auto;border-right:1px solid #25252b}
.nav{display:block;width:100%;padding:15px;
margin-bottom:7px;background:transparent;color:#ddd;
border:0;border-radius:12px;text-align:left;font-size:15px}
.nav:hover,.nav.active{background:#292027;color:white}
.nav.active{border-left:3px solid var(--red)}
main{margin-left:230px;width:calc(100% - 230px);padding:28px}
h2{font-size:25px;margin-bottom:22px;letter-spacing:-.5px}
.categories{display:flex;gap:10px;overflow-x:auto;
margin-bottom:28px;padding-bottom:8px}
.category{background:#25252b;color:#eee;border:0;
padding:11px 19px;border-radius:30px;white-space:nowrap}
.category.active{background:white;color:#111;font-weight:bold}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(245px,1fr));gap:27px 19px}
.video{cursor:pointer;min-width:0;transition:transform .2s}
.video:hover{transform:translateY(-4px)}
.thumb{width:100%;aspect-ratio:16/9;object-fit:cover;
border-radius:15px;background:#25252b}
.video h3{font-size:15px;line-height:1.5;margin:10px 0 5px}
.muted{color:var(--muted);font-size:13px;line-height:1.6}
.avatar{width:39px;height:39px;border-radius:50%;
background:linear-gradient(135deg,#ff303b,#7b1720);
display:flex;align-items:center;justify-content:center;
font-weight:bold;flex-shrink:0}
.details{display:flex;gap:11px}
.uploadbox{background:var(--panel);border:1px solid #303038;
border-radius:18px;padding:24px;margin-bottom:24px}
.field{width:100%;padding:14px;background:#202027;
border:1px solid #38383f;border-radius:10px;color:white;margin:9px 0 17px}
.primary{background:var(--red);color:white;border:0;
padding:14px 22px;border-radius:10px;font-weight:bold}
.secondary{background:#292930;color:white;border:1px solid #3b3b44;
padding:11px 16px;border-radius:25px}
#player{width:100%;max-height:65vh;background:black;border-radius:16px}
.playerbox{max-width:950px;margin:auto}
.actions{display:flex;flex-wrap:wrap;gap:10px;margin:20px 0}
.comment{padding:14px 0;border-bottom:1px solid #303038}
.hidden{display:none!important}
.modal{position:fixed;inset:0;background:#000c;z-index:30;
display:flex;align-items:center;justify-content:center;padding:15px}
.modalbox{background:#1b1b20;padding:25px;border-radius:18px;
width:100%;max-width:410px;max-height:90vh;overflow:auto}
.modalbox h2{margin-bottom:15px}
footer{text-align:center;color:#777;padding:30px;font-size:12px}
@media(max-width:700px){
header{height:62px;padding:0 9px;gap:8px}
.logo{font-size:16px}
.search input{min-width:0;padding:10px;font-size:12px}
.search button{padding:0 12px}
.topbtn{font-size:11px;padding:10px}
aside{top:62px;width:65px;padding:10px 5px}
.nav{font-size:0;text-align:center;padding:16px 3px}
.nav b{font-size:20px}
main{margin-left:65px;width:calc(100% - 65px);padding:17px 10px}
h2{font-size:20px}
.grid{grid-template-columns:repeat(2,minmax(0,1fr));gap:17px 10px}
.video h3{font-size:13px}
.muted{font-size:11px}
.uploadbox{padding:15px}
}
