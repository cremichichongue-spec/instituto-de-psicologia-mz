# instituto-de-psicologia-mz
<!DOCTYPE html>
<html lang="pt">
<head>
<meta charset="UTF-8"/><meta name="viewport" content="width=device-width,initial-scale=1"/>
<title>IPNM — Instituto de Psicologia e Neurociências de Moçambique</title>
<meta name="description" content="Avaliação psicológica profunda, neurociência aplicada e saúde mental organizacional para empresas moçambicanas."/>
<link rel="preconnect" href="https://fonts.googleapis.com"/>
<link href="https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;500;600;700;800;900&family=Barlow:wght@300;400;500;600&display=swap" rel="stylesheet"/>
<style>
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
:root{
  --night:#04080F;--dark:#080F1A;--dark2:#0D1828;--dark3:#152032;
  --p:#8B3FAB;--p2:#6B2A8A;--p-glow:rgba(139,63,171,.18);--p-lt:#F2EAF8;
  --o:#E8651A;--o2:#C9520E;--o-lt:#FDF1EA;
  --g:#5CB044;--g-lt:#EDF8E9;
  --w:#FFFFFF;--f1:#F4F6FA;--f2:#E8ECF2;
  --slate:#6B7A8D;--mid:#9AA5B4;
  --border:rgba(255,255,255,.07);--border2:rgba(255,255,255,.12);
  --blt:rgba(14,24,40,.1);--blt2:rgba(14,24,40,.18);
  --fh:'Barlow Condensed',system-ui,sans-serif;
  --fb:'Barlow',system-ui,sans-serif;
  --T:.25s cubic-bezier(.4,0,.2,1);
}
html{scroll-behavior:smooth}
body{font-family:var(--fb);background:var(--w);color:var(--dark);line-height:1.6;overflow-x:hidden}
::selection{background:var(--p);color:#fff}
a{text-decoration:none;color:inherit}
img{max-width:100%;display:block}

/* NAV */
#nav{position:fixed;top:0;left:0;right:0;z-index:100;height:64px;display:flex;align-items:center;justify-content:space-between;padding:0 56px;background:rgba(4,8,15,.96);backdrop-filter:blur(24px);border-bottom:1px solid var(--border);transition:background var(--T),border-color var(--T)}
#nav.lgt{background:rgba(244,246,250,.97);border-bottom-color:var(--blt2)}
.nl{display:flex;align-items:center;gap:12px;cursor:pointer}
.nl img{height:36px;width:36px;object-fit:contain}
.nl-t{display:flex;flex-direction:column}
.nl-name{font-family:var(--fh);font-size:16px;font-weight:800;letter-spacing:.06em;color:#fff;line-height:1}
#nav.lgt .nl-name{color:var(--dark)}
.nl-sub{font-size:9px;font-weight:500;color:rgba(255,255,255,.3);letter-spacing:.14em;text-transform:uppercase}
#nav.lgt .nl-sub{color:var(--slate)}
.nls{list-style:none;display:flex;align-items:center;gap:32px}
.nls a{font-family:var(--fb);font-size:13px;font-weight:500;color:rgba(255,255,255,.4);letter-spacing:.03em;transition:color var(--T)}
.nls a:hover{color:#fff}
#nav.lgt .nls a{color:var(--slate)}
#nav.lgt .nls a:hover{color:var(--dark)}
.ncta{background:var(--o)!important;color:#fff!important;padding:9px 22px!important;border-radius:4px;font-weight:600!important;transition:background var(--T),transform var(--T)!important}
.ncta:hover{background:var(--o2)!important;transform:translateY(-1px)!important}
.ham{display:none;flex-direction:column;gap:5px;cursor:pointer}
.ham span{display:block;width:20px;height:1.5px;background:#fff;border-radius:1px}
#nav.lgt .ham span{background:var(--dark)}
#mob{display:none;position:fixed;top:64px;left:0;right:0;z-index:99;background:var(--dark);border-bottom:1px solid var(--border);padding:20px 24px 28px}
#mob ul{list-style:none;display:flex;flex-direction:column;gap:12px}
#mob a{font-family:var(--fh);font-size:17px;font-weight:700;letter-spacing:.04em;color:rgba(255,255,255,.65)}

/* BUTTONS */
.btn{display:inline-flex;align-items:center;gap:8px;padding:14px 30px;border-radius:4px;font-family:var(--fb);font-size:15px;font-weight:600;letter-spacing:.02em;cursor:pointer;border:none;transition:all var(--T);text-decoration:none}
.btn-o{background:var(--o);color:#fff}
.btn-o:hover{background:var(--o2);transform:translateY(-2px);box-shadow:0 12px 32px rgba(232,101,26,.35)}
.btn-ghost{background:transparent;color:#fff;border:1px solid rgba(255,255,255,.22)}
.btn-ghost:hover{border-color:rgba(255,255,255,.5);background:rgba(255,255,255,.05);transform:translateY(-2px)}

/* HERO */
#hero{min-height:100vh;background:var(--night);display:grid;grid-template-columns:1fr 420px;align-items:center;gap:64px;padding:112px 56px 80px;position:relative;overflow:hidden}
.h-noise{position:absolute;inset:0;background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 512 512' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='.025'/%3E%3C/svg%3E");background-size:256px;pointer-events:none;z-index:0}
.h-grd{position:absolute;inset:0;background:radial-gradient(ellipse 55% 65% at 85% 45%,rgba(139,63,171,.28) 0%,transparent 65%),radial-gradient(ellipse 35% 45% at 5% 85%,rgba(232,101,26,.14) 0%,transparent 60%);pointer-events:none;z-index:0}
.h-grid{position:absolute;inset:0;background-image:linear-gradient(rgba(255,255,255,.03) 1px,transparent 1px),linear-gradient(90deg,rgba(255,255,255,.03) 1px,transparent 1px);background-size:72px 72px;pointer-events:none;z-index:0}
.hc{position:relative;z-index:2}
.h-label{display:inline-flex;align-items:center;gap:10px;margin-bottom:28px}
.h-label span{font-family:var(--fb);font-size:11px;font-weight:600;letter-spacing:.2em;text-transform:uppercase;color:var(--o)}
.h-label::before{content:'';width:36px;height:1px;background:var(--o)}
h1{font-family:var(--fh);font-size:clamp(62px,7.5vw,100px);font-weight:900;color:#fff;line-height:.96;letter-spacing:-.02em;margin-bottom:28px;text-transform:uppercase}
h1 .p{color:var(--p)}
h1 .o{color:var(--o)}
.h-desc{font-size:17px;font-weight:300;color:rgba(255,255,255,.48);line-height:1.85;max-width:520px;margin-bottom:40px}
.h-desc strong{color:rgba(255,255,255,.75);font-weight:500}
.h-btns{display:flex;gap:14px;flex-wrap:wrap}
.h-stats{display:grid;grid-template-columns:repeat(3,1fr);margin-top:64px;border:1px solid var(--border);border-radius:6px;overflow:hidden}
.hs{padding:22px 20px;border-right:1px solid var(--border);transition:background var(--T)}
.hs:last-child{border-right:none}
.hs:hover{background:rgba(139,63,171,.1)}
.hs-n{font-family:var(--fh);font-size:44px;font-weight:900;color:#fff;line-height:1;letter-spacing:-.02em}
.hs-n sup{font-size:22px;color:var(--p);letter-spacing:0}
.hs-l{font-size:10px;font-weight:500;color:rgba(255,255,255,.28);text-transform:uppercase;letter-spacing:.12em;margin-top:4px}
/* Hero right panel */
.hpanel{position:relative;z-index:2;background:rgba(255,255,255,.04);border:1px solid var(--border2);border-radius:8px;padding:28px}
.hpanel-hd{font-family:var(--fh);font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:.16em;color:rgba(255,255,255,.28);margin-bottom:20px;padding-bottom:16px;border-bottom:1px solid var(--border)}
.hrow{display:flex;gap:14px;padding:16px 0;border-bottom:1px solid rgba(255,255,255,.05)}
.hrow:last-child{border-bottom:none}
.hrow-ic{width:36px;height:36px;border-radius:6px;flex-shrink:0;display:flex;align-items:center;justify-content:center;font-size:16px}
.ic-p{background:rgba(139,63,171,.2);border:1px solid rgba(139,63,171,.3)}
.ic-o{background:rgba(232,101,26,.18);border:1px solid rgba(232,101,26,.25)}
.ic-g{background:rgba(92,176,68,.15);border:1px solid rgba(92,176,68,.22)}
.hrow-t{font-size:13px;color:rgba(255,255,255,.5);line-height:1.5}
.hrow-t strong{display:block;font-size:14px;color:#fff;font-weight:600;margin-bottom:2px}

/* SECTION BASE */
section{padding:96px 56px}
.label{font-family:var(--fb);font-size:10px;font-weight:700;letter-spacing:.2em;text-transform:uppercase;color:var(--p);display:flex;align-items:center;gap:10px;margin-bottom:16px}
.label::before{content:'';width:28px;height:2px;background:var(--p)}
.label.w{color:var(--o)}.label.w::before{background:var(--o)}
h2{font-family:var(--fh);font-size:clamp(44px,5.5vw,72px);font-weight:900;letter-spacing:-.02em;line-height:1.0;text-transform:uppercase;color:var(--dark);margin-bottom:18px}
h2 em{font-style:normal;color:var(--p)}
h2.wt{color:#fff}h2.wt em{color:var(--o)}
.sub{font-size:17px;font-weight:300;color:var(--slate);max-width:600px;line-height:1.8}
.sub.wt{color:rgba(255,255,255,.42)}
.shd{margin-bottom:64px}

/* STRIP */
#strip{background:var(--p);padding:24px 56px;display:flex;align-items:center;justify-content:space-between;gap:20px;flex-wrap:wrap}
.strip-t{font-family:var(--fh);font-size:clamp(16px,2vw,24px);font-weight:700;color:#fff;letter-spacing:-.01em;max-width:720px}
.strip-b{background:#fff;color:var(--p);padding:11px 24px;border-radius:4px;font-size:13px;font-weight:700;font-family:var(--fb);letter-spacing:.04em;text-transform:uppercase;flex-shrink:0;transition:all var(--T);text-decoration:none}
.strip-b:hover{background:var(--o-lt);color:var(--o)}

/* DIFERENCIAL */
#dif{background:var(--f1)}
.dif-wrap{display:grid;grid-template-columns:1fr 56px 1fr;gap:0;align-items:start}
.dcol{background:var(--w);border:1px solid var(--blt2);border-radius:8px;overflow:hidden}
.dcol-h{padding:22px 28px;border-bottom:1px solid var(--blt);display:flex;align-items:center;gap:12px}
.dcol-h h3{font-family:var(--fh);font-size:17px;font-weight:800;letter-spacing:.02em;text-transform:uppercase}
.badge{font-size:9px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;padding:3px 10px;border-radius:3px}
.b-gray{background:var(--f2);color:var(--slate)}.b-p{background:var(--p-lt);color:var(--p)}
.dcol-b{padding:6px 0}
.di{display:flex;align-items:flex-start;gap:14px;padding:14px 28px;border-bottom:1px solid rgba(14,24,40,.05)}
.di:last-child{border-bottom:none}
.dm{width:20px;height:20px;border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:10px;font-weight:700;flex-shrink:0;margin-top:2px}
.dm.n{background:#FEE2E2;color:#DC2626}.dm.y{background:var(--g-lt);color:var(--g)}
.di-t strong{display:block;font-size:14px;font-weight:600;margin-bottom:3px}
.di-t span{font-size:12px;color:var(--slate);line-height:1.55}
.vs-col{display:flex;flex-direction:column;align-items:center;justify-content:center;padding-top:64px;gap:10px}
.vs-c{width:44px;height:44px;border-radius:50%;background:var(--p);display:flex;align-items:center;justify-content:center;font-family:var(--fh);font-size:13px;font-weight:900;color:#fff;box-shadow:0 0 0 8px rgba(139,63,171,.12)}
.vs-l{width:1px;height:44px;background:var(--blt2)}

/* AVALIAÇÃO */
#av{background:var(--dark);padding:96px 56px}
.av-top{display:grid;grid-template-columns:1fr 1fr;gap:72px;align-items:center;margin-bottom:72px}
.av-tag{display:inline-block;background:rgba(232,101,26,.15);border:1px solid rgba(232,101,26,.28);color:var(--o);font-size:10px;font-weight:700;letter-spacing:.16em;text-transform:uppercase;padding:6px 16px;border-radius:3px;margin-bottom:22px}
.av-claim{font-size:16px;font-weight:300;color:rgba(255,255,255,.42);line-height:1.9;border-left:3px solid rgba(139,63,171,.45);padding-left:22px;margin-top:24px}
.av-stats{display:grid;grid-template-columns:1fr 1fr;gap:2px;background:rgba(255,255,255,.06);border-radius:8px;overflow:hidden}
.avs{background:rgba(255,255,255,.03);padding:28px}
.avs-n{font-family:var(--fh);font-size:52px;font-weight:900;color:#fff;line-height:1;letter-spacing:-.02em}
.avs-n em{font-size:26px;font-style:normal;color:var(--o)}
.avs-l{font-size:10px;font-weight:500;color:rgba(255,255,255,.28);text-transform:uppercase;letter-spacing:.12em;margin-top:6px;line-height:1.5}
/* Tech grid */
.tg{display:grid;grid-template-columns:repeat(3,1fr);gap:2px;background:rgba(255,255,255,.06);border-radius:8px;overflow:hidden}
.tc{background:rgba(255,255,255,.025);padding:34px 28px;transition:background var(--T);position:relative}
.tc::before{content:'';position:absolute;top:0;left:0;right:0;height:3px;background:linear-gradient(90deg,var(--p),var(--o));transform:scaleX(0);transform-origin:left;transition:transform var(--T)}
.tc:hover{background:rgba(139,63,171,.1)}.tc:hover::before{transform:scaleX(1)}
.tc-no{font-family:var(--fb);font-size:10px;font-weight:600;letter-spacing:.18em;text-transform:uppercase;color:rgba(255,255,255,.18);margin-bottom:18px}
.tc-ic{width:48px;height:48px;border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:22px;margin-bottom:18px}
.tic-p{background:rgba(139,63,171,.2);border:1px solid rgba(139,63,171,.3)}
.tic-o{background:rgba(232,101,26,.15);border:1px solid rgba(232,101,26,.25)}
.tic-g{background:rgba(92,176,68,.14);border:1px solid rgba(92,176,68,.22)}
.tc h3{font-family:var(--fh);font-size:20px;font-weight:800;color:#fff;letter-spacing:.01em;text-transform:uppercase;margin-bottom:10px}
.tc p{font-size:13px;color:rgba(255,255,255,.38);line-height:1.75;margin-bottom:18px}
.tags{display:flex;flex-wrap:wrap;gap:6px}
.tag{font-size:10px;font-weight:600;letter-spacing:.06em;padding:3px 10px;border-radius:3px;background:rgba(255,255,255,.06);color:rgba(255,255,255,.38);border:1px solid rgba(255,255,255,.08);text-transform:uppercase}

/* SAÚDE MENTAL */
#sm{background:var(--w)}
.sm-wrap{display:grid;grid-template-columns:340px 1fr;gap:56px;align-items:start}
.sm-left{position:sticky;top:80px}
.sm-desc{font-size:15px;font-weight:300;color:var(--slate);line-height:1.8;margin-bottom:32px}
.phase-nav{display:flex;flex-direction:column;gap:6px}
.pn{display:flex;align-items:center;gap:12px;padding:13px 18px;border-radius:6px;border:1px solid var(--blt2);cursor:pointer;transition:all var(--T)}
.pn:hover,.pn.on{background:var(--p-lt);border-color:rgba(139,63,171,.25)}
.pn-dot{width:8px;height:8px;border-radius:50%;background:var(--f2);flex-shrink:0;transition:background var(--T)}
.pn.on .pn-dot,.pn:hover .pn-dot{background:var(--p)}
.pn-label{font-family:var(--fb);font-size:13px;font-weight:600;color:var(--slate);transition:color var(--T)}
.pn.on .pn-label,.pn:hover .pn-label{color:var(--p)}
/* Phase accordion */
.phases{display:flex;flex-direction:column;gap:2px;background:var(--f2);border-radius:8px;overflow:hidden}
.ph{background:var(--w);border-bottom:1px solid var(--f2);transition:all var(--T)}
.ph:last-child{border-bottom:none}
.phh{display:flex;align-items:center;gap:18px;padding:24px 28px;cursor:pointer}
.phn{font-family:var(--fh);font-size:30px;font-weight:900;color:var(--f2);width:44px;flex-shrink:0;transition:color var(--T);letter-spacing:-.02em}
.ph.op .phn{color:var(--p)}
.phhd h3{font-family:var(--fh);font-size:20px;font-weight:800;text-transform:uppercase;letter-spacing:.02em;margin-bottom:2px}
.phhd span{font-size:12px;color:var(--slate)}
.pha{margin-left:auto;width:30px;height:30px;border:1px solid var(--blt2);border-radius:50%;display:flex;align-items:center;justify-content:center;font-size:12px;color:var(--slate);transition:all var(--T);flex-shrink:0}
.ph.op .pha{background:var(--p);border-color:var(--p);color:#fff;transform:rotate(180deg)}
.phb{max-height:0;overflow:hidden;transition:max-height .4s ease}
.ph.op .phb{max-height:700px}
.phbi{padding:0 28px 28px 90px}
.phdur{display:inline-flex;align-items:center;gap:6px;background:var(--p-lt);color:var(--p);font-size:11px;font-weight:700;padding:5px 14px;border-radius:999px;margin-bottom:16px}
.phdesc{font-size:14px;color:var(--slate);line-height:1.8;margin-bottom:20px}
.phg{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.phi{background:var(--f1);border-radius:6px;padding:16px 18px;border-left:3px solid var(--p)}
.phi h4{font-family:var(--fh);font-size:15px;font-weight:800;text-transform:uppercase;letter-spacing:.02em;margin-bottom:4px}
.phi p{font-size:12px;color:var(--slate);line-height:1.6}

/* SERVIÇOS */
#sv{background:var(--f1)}
.sg{display:grid;grid-template-columns:repeat(3,1fr);gap:1px;background:var(--blt2);border-radius:8px;overflow:hidden;border:1px solid var(--blt2)}
.sc{background:var(--w);padding:36px 28px;transition:background var(--T);cursor:default}
.sc:hover{background:var(--p-lt)}
.sc-no{font-family:var(--fh);font-size:11px;font-weight:700;letter-spacing:.2em;color:rgba(14,24,40,.15);text-transform:uppercase;margin-bottom:20px}
.sc-ic{width:44px;height:44px;border-radius:8px;display:flex;align-items:center;justify-content:center;font-size:20px;background:var(--f1);margin-bottom:18px;transition:background var(--T)}
.sc:hover .sc-ic{background:rgba(139,63,171,.1)}
.sc h3{font-family:var(--fh);font-size:22px;font-weight:800;text-transform:uppercase;letter-spacing:.01em;margin-bottom:10px;transition:color var(--T)}
.sc:hover h3{color:var(--p)}
.sc p{font-size:13px;color:var(--slate);line-height:1.75;margin-bottom:18px}
.stags{display:flex;flex-wrap:wrap;gap:6px}
.stag{font-size:10px;font-weight:600;letter-spacing:.06em;text-transform:uppercase;padding:3px 10px;border-radius:3px;background:var(--f1);color:var(--slate);border:1px solid var(--blt2);transition:all var(--T)}
.sc:hover .stag{background:rgba(139,63,171,.08);color:var(--p);border-color:rgba(139,63,171,.2)}

/* PROCESSO */
#proc{background:var(--dark2);padding:96px 56px}
.proc-g{display:grid;grid-template-columns:repeat(4,1fr);gap:2px;background:rgba(255,255,255,.05);border-radius:8px;overflow:hidden}
.ps{background:rgba(255,255,255,.02);padding:36px 26px;transition:background var(--T);position:relative}
.ps:hover{background:rgba(139,63,171,.1)}
.ps::before{content:attr(data-n);font-family:var(--fh);font-size:88px;font-weight:900;color:rgba(255,255,255,.04);position:absolute;top:8px;right:14px;line-height:1;letter-spacing:-.04em}
.ps-ic{font-size:26px;margin-bottom:18px}
.ps h4{font-family:var(--fh);font-size:18px;font-weight:800;color:#fff;text-transform:uppercase;letter-spacing:.03em;margin-bottom:10px}
.ps p{font-size:13px;color:rgba(255,255,255,.35);line-height:1.75}

/* PORTAL */
#em{background:var(--w)}
.pw{display:grid;grid-template-columns:1fr 1.3fr;gap:72px;align-items:start}
.pw-desc{font-size:15px;font-weight:300;color:var(--slate);line-height:1.85;margin-bottom:32px}
.pbs{list-style:none;display:flex;flex-direction:column;gap:10px}
.pb{display:flex;align-items:flex-start;gap:12px;padding:16px 18px;border:1px solid var(--blt2);border-radius:6px;background:var(--f1)}
.pb::before{content:'';width:20px;height:20px;border-radius:50%;flex-shrink:0;background:var(--g-lt);border:1px solid var(--g);background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='%235CB044' stroke-width='2.5'%3E%3Cpolyline points='20 6 9 17 4 12'/%3E%3C/svg%3E");background-size:13px;background-position:center;background-repeat:no-repeat;margin-top:2px}
.pb-t strong{display:block;font-size:14px;font-weight:600;margin-bottom:2px}
.pb-t span{font-size:13px;color:var(--slate)}
.pwf{background:var(--dark);border-radius:8px;padding:44px}
.pwf-tit{font-family:var(--fh);font-size:30px;font-weight:900;color:#fff;text-transform:uppercase;letter-spacing:-.01em;margin-bottom:6px}
.pwf-s{font-size:13px;color:rgba(255,255,255,.32);margin-bottom:32px}
.frow{display:grid;grid-template-columns:1fr 1fr;gap:14px;margin-bottom:14px}
.frow.full{grid-template-columns:1fr}
.fg{display:flex;flex-direction:column;gap:6px}
.fg label{font-size:10px;font-weight:700;letter-spacing:.14em;text-transform:uppercase;color:rgba(255,255,255,.32)}
.fg input,.fg select,.fg textarea{padding:12px 16px;background:rgba(255,255,255,.06);border:1px solid rgba(255,255,255,.1);border-radius:6px;font-family:var(--fb);font-size:14px;color:#fff;outline:none;width:100%;transition:border-color var(--T),box-shadow var(--T)}
.fg input::placeholder,.fg textarea::placeholder{color:rgba(255,255,255,.18)}
.fg input:focus,.fg select:focus,.fg textarea:focus{border-color:var(--p);box-shadow:0 0 0 3px var(--p-glow)}
.fg select option{background:var(--dark2);color:#fff}
.fg textarea{resize:vertical;min-height:110px}
.btn-f{width:100%;background:var(--o);color:#fff;border:none;padding:16px;border-radius:6px;font-family:var(--fh);font-size:18px;font-weight:800;letter-spacing:.04em;text-transform:uppercase;cursor:pointer;margin-top:8px;transition:all var(--T)}
.btn-f:hover{background:var(--o2);transform:translateY(-1px);box-shadow:0 10px 28px rgba(232,101,26,.35)}
#fok{display:none;text-align:center;padding:48px 20px;color:#fff}
#fok .fi{font-size:44px;margin-bottom:14px}
#fok h4{font-family:var(--fh);font-size:30px;font-weight:900;text-transform:uppercase;margin-bottom:8px}
#fok p{font-size:14px;color:rgba(255,255,255,.4)}

/* CONTEÚDOS */
#ct{background:var(--f1)}
.afrow{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:44px}
.af{padding:8px 18px;border-radius:4px;font-family:var(--fb);font-size:11px;font-weight:700;letter-spacing:.08em;text-transform:uppercase;border:1px solid var(--blt2);background:var(--w);color:var(--slate);cursor:pointer;transition:all var(--T)}
.af.on,.af:hover{background:var(--p);color:#fff;border-color:var(--p)}
.ag{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.ac{background:var(--w);border:1px solid var(--blt2);border-radius:8px;overflow:hidden;transition:all var(--T)}
.ac:hover{box-shadow:0 12px 40px rgba(14,24,40,.1);transform:translateY(-3px)}
.ath{height:160px;display:flex;align-items:center;justify-content:center;font-size:40px;position:relative}
.atp{background:linear-gradient(135deg,#EDE9FD,#C9AEF0)}.ato{background:linear-gradient(135deg,#FDF0E8,#F5B88A)}.atg{background:linear-gradient(135deg,#EDF8EB,#A8D98F)}.atd{background:linear-gradient(135deg,#0D1626,#2D1F3D)}
.acat{position:absolute;top:12px;left:12px;font-size:9px;font-weight:700;letter-spacing:.12em;text-transform:uppercase;padding:4px 10px;border-radius:3px;background:rgba(255,255,255,.9);color:var(--p)}
.ab{padding:22px}
.am{font-size:11px;color:var(--mid);margin-bottom:8px;display:flex;gap:10px}
.ac h3{font-family:var(--fh);font-size:19px;font-weight:800;text-transform:uppercase;letter-spacing:.01em;line-height:1.25;margin-bottom:10px}
.ab p{font-size:13px;color:var(--slate);line-height:1.7;margin-bottom:16px}
.alink{font-family:var(--fb);font-size:12px;font-weight:700;color:var(--p);display:flex;align-items:center;gap:6px;letter-spacing:.06em;text-transform:uppercase;transition:gap var(--T)}
.ac:hover .alink{gap:10px}

/* EQUIPA */
#eq{background:var(--dark2);padding:96px 56px}
.tmg{display:grid;grid-template-columns:repeat(4,1fr);gap:20px}
.tmc{background:rgba(255,255,255,.04);border:1px solid var(--border);border-radius:8px;overflow:hidden;transition:border-color var(--T)}
.tmc:hover{border-color:rgba(139,63,171,.35)}
.tmt{height:140px;display:flex;align-items:center;justify-content:center;font-size:40px;background:linear-gradient(135deg,rgba(139,63,171,.15),rgba(232,101,26,.07))}
.tmb{padding:22px 18px}
.tmb h4{font-family:var(--fh);font-size:17px;font-weight:800;text-transform:uppercase;letter-spacing:.02em;color:#fff;margin-bottom:4px}
.tmr{font-size:10px;font-weight:700;color:var(--p);text-transform:uppercase;letter-spacing:.12em;margin-bottom:10px}
.tmb p{font-size:12px;color:rgba(255,255,255,.35);line-height:1.65}

/* TESTEMUNHOS */
#ts{background:var(--w)}
.tsg{display:grid;grid-template-columns:repeat(3,1fr);gap:20px}
.tsk{background:var(--f1);border:1px solid var(--blt2);border-radius:8px;padding:34px 28px;transition:box-shadow var(--T)}
.tsk:hover{box-shadow:0 8px 32px rgba(14,24,40,.08)}
.qm{font-family:var(--fh);font-size:64px;font-weight:900;line-height:.55;color:var(--p);opacity:.18;margin-bottom:14px}
.stars{color:var(--o);font-size:13px;margin-bottom:12px;letter-spacing:2px}
.tsk p{font-size:14px;color:var(--slate);line-height:1.85;font-style:italic;margin-bottom:22px}
.ta{display:flex;align-items:center;gap:12px}
.tav{width:42px;height:42px;border-radius:50%;background:linear-gradient(135deg,var(--p),var(--p2));display:flex;align-items:center;justify-content:center;font-family:var(--fh);font-size:13px;font-weight:900;color:#fff}
.tai strong{font-family:var(--fh);font-size:15px;font-weight:700;display:block}
.tai span{font-size:12px;color:var(--slate)}

/* CONTACTO */
#ctc{background:var(--dark);padding:96px 56px}
.cg{display:grid;grid-template-columns:1fr 1fr;gap:64px}
.ccs{display:flex;flex-direction:column;gap:14px;margin-top:32px}
.cc{display:flex;align-items:flex-start;gap:16px;background:rgba(255,255,255,.04);border:1px solid var(--border);border-radius:8px;padding:20px 24px;transition:background var(--T)}
.cc:hover{background:rgba(139,63,171,.1)}
.cci{width:40px;height:40px;border-radius:6px;background:rgba(139,63,171,.2);flex-shrink:0;display:flex;align-items:center;justify-content:center;font-size:18px}
.cc h4{font-family:var(--fb);font-size:10px;font-weight:700;letter-spacing:.14em;text-transform:uppercase;color:rgba(255,255,255,.28);margin-bottom:4px}
.cc p{font-size:15px;color:#fff;font-weight:400}
.cmap{background:rgba(255,255,255,.03);border:1px solid var(--border);border-radius:8px;height:340px;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:16px;padding:40px}
.cmap .ci{font-size:40px;opacity:.25}
.cmap p{font-size:14px;color:rgba(255,255,255,.28);text-align:center}
.mbtn{padding:12px 24px;background:rgba(139,63,171,.18);border:1px solid rgba(139,63,171,.35);border-radius:4px;font-size:11px;font-weight:700;color:#D4A8F0;letter-spacing:.1em;text-transform:uppercase;transition:all var(--T);text-decoration:none}
.mbtn:hover{background:rgba(139,63,171,.35)}

/* FOOTER */
footer{background:#020408;padding:60px 56px 32px;border-top:1px solid rgba(255,255,255,.05)}
.ft{display:grid;grid-template-columns:2fr 1fr 1fr 1fr;gap:48px;margin-bottom:48px}
.fb-b{font-size:13px;color:rgba(255,255,255,.22);line-height:1.85;margin-top:16px;max-width:260px}
.fl{display:flex;align-items:center;gap:10px}
.fl img{height:34px;filter:brightness(0)invert(1)opacity(.75)}
.fl-n{font-family:var(--fh);font-size:15px;font-weight:900;color:#fff;letter-spacing:.06em;text-transform:uppercase}
.fc h5{font-family:var(--fb);font-size:10px;font-weight:700;letter-spacing:.16em;text-transform:uppercase;color:rgba(255,255,255,.22);margin-bottom:18px}
.fc ul{list-style:none;display:flex;flex-direction:column;gap:10px}
.fc ul a{font-size:13px;color:rgba(255,255,255,.38);transition:color var(--T)}
.fc ul a:hover{color:rgba(255,255,255,.8)}
.fbot{border-top:1px solid rgba(255,255,255,.05);padding-top:28px;display:flex;justify-content:space-between;align-items:center}
.fbot p{font-size:12px;color:rgba(255,255,255,.18)}
.socs{display:flex;gap:8px}
.soc{width:34px;height:34px;border-radius:4px;border:1px solid rgba(255,255,255,.08);background:rgba(255,255,255,.04);display:flex;align-items:center;justify-content:center;font-size:11px;font-weight:700;font-family:var(--fh);color:rgba(255,255,255,.28);cursor:pointer;transition:all var(--T)}
.soc:hover{background:rgba(139,63,171,.28);border-color:rgba(139,63,171,.5);color:#D4A8F0}

/* REVEAL */
.rev{opacity:0;transform:translateY(24px);transition:opacity .6s ease,transform .6s ease}
.rev.in{opacity:1;transform:none}

/* RESPONSIVE */
@media(max-width:1024px){
  #nav{padding:0 24px}.nls{display:none}.ham{display:flex}
  section,#av,#proc,#eq,#ctc{padding:64px 24px}
  #hero{grid-template-columns:1fr;padding:100px 24px 64px}
  .hpanel{display:none}
  .h-stats{grid-template-columns:1fr 1fr 1fr}
  .av-top{grid-template-columns:1fr;gap:40px}.av-stats{grid-template-columns:1fr 1fr}
  .tg{grid-template-columns:1fr 1fr}
  .sm-wrap{grid-template-columns:1fr}.sm-left{position:static}
  .sg{grid-template-columns:1fr}
  .proc-g{grid-template-columns:1fr 1fr}
  .pw{grid-template-columns:1fr;gap:40px}
  .ag{grid-template-columns:1fr 1fr}
  .tmg{grid-template-columns:1fr 1fr}
  .tsg{grid-template-columns:1fr}
  .cg{grid-template-columns:1fr;gap:40px}
  .ft{grid-template-columns:1fr 1fr;gap:32px}
  .fbot{flex-direction:column;gap:14px;text-align:center}
  .dif-wrap{grid-template-columns:1fr}
  .vs-col{flex-direction:row;padding-top:0;padding:6px 0}.vs-l{width:40px;height:1px}
  #strip{padding:20px 24px}
}
@media(max-width:640px){
  h1{font-size:52px}
  .h-stats{grid-template-columns:1fr 1fr}
  .ag{grid-template-columns:1fr}
  .proc-g{grid-template-columns:1fr}
  .tg{grid-template-columns:1fr}
  .phg{grid-template-columns:1fr}
  .phbi{padding:0 18px 24px}
  .ft{grid-template-columns:1fr}
  .frow{grid-template-columns:1fr}
}
</style>
</head>
<body>

<!-- NAV -->
<nav id="nav">
  <a class="nl" href="#hero">
    <img src="logo.png" alt="IPNM" onerror="this.style.display='none'"/>
    <div class="nl-t"><div class="nl-name">IPNM</div><div class="nl-sub">Moçambique</div></div>
  </a>
  <ul class="nls">
    <li><a href="#dif">Sobre</a></li>
    <li><a href="#av">Avaliação</a></li>
    <li><a href="#sm">Saúde Mental</a></li>
    <li><a href="#sv">Serviços</a></li>
    <li><a href="#ct">Conteúdos</a></li>
    <li><a href="#ctc">Contacto</a></li>
    <li><a href="#em" class="ncta">Solicitar serviço</a></li>
  </ul>
  <div class="ham" onclick="MM()"><span></span><span></span><span></span></div>
</nav>
<div id="mob">
  <ul>
    <li><a href="#dif" onclick="MM()">O que nos distingue</a></li>
    <li><a href="#av" onclick="MM()">Avaliação Psicológica</a></li>
    <li><a href="#sm" onclick="MM()">Saúde Mental</a></li>
    <li><a href="#sv" onclick="MM()">Serviços</a></li>
    <li><a href="#em" onclick="MM()">Para Empresas</a></li>
    <li style="margin-top:8px"><a href="#em" class="btn btn-o" style="justify-content:center" onclick="MM()">Solicitar serviço →</a></li>
  </ul>
</div>

<!-- HERO -->
<section id="hero">
  <div class="h-noise"></div><div class="h-grd"></div><div class="h-grid"></div>
  <div class="hc">
    <div class="h-label"><span>Instituto de referência em Moçambique</span></div>
    <h1>Onde a ciência<br/>da mente <span class="p">transforma</span><br/><span class="o">organizações</span></h1>
    <p class="h-desc">Avaliação psicológica profunda, neurociência aplicada e programas estruturados de saúde mental. <strong>Não somos uma agência de recrutamento</strong> — somos cientistas do comportamento humano.</p>
    <div class="h-btns">
      <a href="#em" class="btn btn-o">Solicitar avaliação →</a>
      <a href="#av" class="btn btn-ghost">Ver tecnologias</a>
    </div>
    <div class="h-stats">
      <div class="hs"><div class="hs-n">+80<sup>org</sup></div><div class="hs-l">Organizações avaliadas</div></div>
      <div class="hs"><div class="hs-n">12<sup>+</sup></div><div class="hs-l">Instrumentos validados</div></div>
      <div class="hs"><div class="hs-n">98<sup>%</sup></div><div class="hs-l">Taxa de satisfação</div></div>
    </div>
  </div>
  <div class="hpanel">
    <div class="hpanel-hd">Capacidades únicas no mercado</div>
    <div class="hrow"><div class="hrow-ic ic-p">🧠</div><div class="hrow-t"><strong>Perfis neuropsicológicos completos</strong>Mapeamento cognitivo e comportamental com instrumentos internacionais validados</div></div>
    <div class="hrow"><div class="hrow-ic ic-o">🔬</div><div class="hrow-t"><strong>Avaliação preditiva de desempenho</strong>Modelos científicos com 76% de precisão na previsão de sucesso profissional</div></div>
    <div class="hrow"><div class="hrow-ic ic-g">📊</div><div class="hrow-t"><strong>Diagnóstico organizacional 360°</strong>Mapeamento completo do clima, cultura e riscos psicossociais</div></div>
  </div>
</section>

<!-- STRIP -->
<div id="strip">
  <p class="strip-t">Não fazemos triagem de CVs. Fazemos ciência do comportamento — avaliação profunda que separa o potencial real das aparências.</p>
  <a href="#dif" class="strip-b">Ver a diferença →</a>
</div>

<!-- DIFERENCIAL -->
<section id="dif">
  <div class="shd rev">
    <div class="label">Posicionamento</div>
    <h2>O que nos <em>distingue</em><br/>das agências comuns</h2>
    <p class="sub">O mercado moçambicano tem muitas empresas de recrutamento. O IPNM faz algo fundamentalmente diferente e mais profundo.</p>
  </div>
  <div class="dif-wrap rev" style="transition-delay:.1s">
    <div class="dcol">
      <div class="dcol-h"><h3>Agências de recrutamento</h3><span class="badge b-gray">Mercado padrão</span></div>
      <div class="dcol-b">
        <div class="di"><div class="dm n">✕</div><div class="di-t"><strong>Triagem de currículos</strong><span>Avaliação superficial baseada em historial e entrevistas não estruturadas sem base científica</span></div></div>
        <div class="di"><div class="dm n">✕</div><div class="di-t"><strong>Perfil genérico de competências</strong><span>Listas de "soft skills" sem instrumentos validados nem metodologia clínica rigorosa</span></div></div>
        <div class="di"><div class="dm n">✕</div><div class="di-t"><strong>Sem seguimento pós-contratação</strong><span>A relação termina na assinatura do contrato — nenhuma medição de resultados a médio prazo</span></div></div>
        <div class="di"><div class="dm n">✕</div><div class="di-t"><strong>Sem diagnóstico organizacional</strong><span>Foco exclusivo no candidato, ignorando a cultura e as dinâmicas da equipa receptora</span></div></div>
        <div class="di"><div class="dm n">✕</div><div class="di-t"><strong>Sem saúde mental estruturada</strong><span>O bem-estar psicológico está completamente ausente dos processos de gestão de talento</span></div></div>
      </div>
    </div>
    <div class="vs-col"><div class="vs-l"></div><div class="vs-c">VS</div><div class="vs-l"></div></div>
    <div class="dcol" style="border-color:rgba(139,63,171,.35);box-shadow:0 0 0 1px rgba(139,63,171,.1)">
      <div class="dcol-h" style="background:var(--p-lt)"><h3 style="color:var(--p2)">Instituto IPNM</h3><span class="badge b-p">Abordagem científica</span></div>
      <div class="dcol-b">
        <div class="di"><div class="dm y">✓</div><div class="di-t"><strong>Avaliação neuropsicológica profunda</strong><span>Bateria de 6–10 instrumentos validados internacionalmente, adaptados ao contexto moçambicano</span></div></div>
        <div class="di"><div class="dm y">✓</div><div class="di-t"><strong>Perfil comportamental e cognitivo</strong><span>Mapeamento de personalidade, inteligência emocional, cognição e padrões de liderança com dados reais</span></div></div>
        <div class="di"><div class="dm y">✓</div><div class="di-t"><strong>Acompanhamento científico a 12 meses</strong><span>Medição de resultados a 3, 6 e 12 meses com relatórios de impacto mensuráveis e accionáveis</span></div></div>
        <div class="di"><div class="dm y">✓</div><div class="di-t"><strong>Diagnóstico sistémico 360°</strong><span>Pessoa + equipa + cultura + liderança + risco psicossocial — visão completa da organização</span></div></div>
        <div class="di"><div class="dm y">✓</div><div class="di-t"><strong>Programa integrado de saúde mental</strong><span>3 fases — prevenção, intervenção e monitorização — com indicadores de impacto e ROI</span></div></div>
      </div>
    </div>
  </div>
</section>

<!-- AVALIAÇÃO -->
<section id="av">
  <div class="av-top rev">
    <div>
      <div class="av-tag">Tecnologia de Avaliação</div>
      <h2 class="wt" style="font-size:clamp(42px,5vw,64px)">Instrumentos de<br/><em>precisão científica</em></h2>
      <p class="av-claim">Utilizamos uma bateria de instrumentos psicométricos internacionalmente validados — adaptados ao contexto cultural moçambicano — para produzir avaliações com exactidão que nenhuma entrevista convencional consegue alcançar.</p>
    </div>
    <div class="av-stats rev" style="transition-delay:.1s">
      <div class="avs"><div class="avs-n">6–10<em></em></div><div class="avs-l">Instrumentos por avaliação completa</div></div>
      <div class="avs"><div class="avs-n">76<em>%</em></div><div class="avs-l">Precisão preditiva de desempenho</div></div>
      <div class="avs"><div class="avs-n">48<em>h</em></div><div class="avs-l">Relatório completo entregue</div></div>
      <div class="avs"><div class="avs-n">ISO</div><div class="avs-l">Protocolos internacionais</div></div>
    </div>
  </div>
  <div class="tg rev" style="transition-delay:.15s">
    <div class="tc"><div class="tc-no">01 — Personalidade</div><div class="tc-ic tic-p">🧬</div><h3>Perfil de Personalidade</h3><p>Avaliação multidimensional dos traços de personalidade no trabalho com NEO-PI-R e OPQ32. Mede abertura, conscienciosidade, extroversão, amabilidade e estabilidade emocional aplicados ao contexto organizacional.</p><div class="tags"><span class="tag">NEO-PI-R</span><span class="tag">Big Five</span><span class="tag">OPQ32</span></div></div>
    <div class="tc"><div class="tc-no">02 — Cognitivo</div><div class="tc-ic tic-o">⚡</div><h3>Avaliação Cognitiva</h3><p>Mapeamento de raciocínio abstracto, verbal, numérico, velocidade de processamento e memória de trabalho. Prediz adaptabilidade, aprendizagem e tomada de decisão sob pressão real.</p><div class="tags"><span class="tag">Raven's APM</span><span class="tag">Watson-Glaser</span><span class="tag">WAIS</span></div></div>
    <div class="tc"><div class="tc-no">03 — Emocional</div><div class="tc-ic tic-g">💡</div><h3>Inteligência Emocional</h3><p>Avaliação das competências emocionais críticas: percepção emocional, regulação, empatia e gestão de relações. Modelo EQ-i 2.0 adaptado ao contexto cultural africano e moçambicano.</p><div class="tags"><span class="tag">EQ-i 2.0</span><span class="tag">MSCEIT</span><span class="tag">TLQ</span></div></div>
    <div class="tc"><div class="tc-no">04 — Comportamental</div><div class="tc-ic tic-p">🎯</div><h3>Perfil Comportamental</h3><p>Análise de padrões de comportamento, estilos de comunicação, motivadores e adaptabilidade. Prevê como o indivíduo age sob pressão, em equipa e em mudanças organizacionais.</p><div class="tags"><span class="tag">DISC</span><span class="tag">Hogan</span><span class="tag">Values</span></div></div>
    <div class="tc"><div class="tc-no">05 — Organizacional</div><div class="tc-ic tic-o">🏢</div><h3>Diagnóstico Climático</h3><p>Avaliação sistémica do clima psicológico, cultura, engagement, riscos psicossociais e burnout. Mapas de calor por departamento com recomendações estratégicas de intervenção prioritizada.</p><div class="tags"><span class="tag">OCQ</span><span class="tag">UWES</span><span class="tag">Maslach</span></div></div>
    <div class="tc"><div class="tc-no">06 — Preditivo</div><div class="tc-ic tic-g">📈</div><h3>Modelagem Preditiva</h3><p>Integração de todos os instrumentos numa pontuação composta que prevê desempenho, adequação cultural e potencial de liderança. Relatório com recomendações estratégicas accionáveis e benchmarks.</p><div class="tags"><span class="tag">Análise preditiva</span><span class="tag">Relatório 360°</span><span class="tag">Benchmarks</span></div></div>
  </div>
</section>

<!-- SAÚDE MENTAL -->
<section id="sm">
  <div class="sm-wrap">
    <div class="sm-left rev">
      <div class="label">Programa estruturado</div>
      <h2 style="font-size:clamp(38px,4vw,56px)">Saúde mental<br/>nas <em>organizações</em></h2>
      <p class="sm-desc">A saúde mental no trabalho não é um benefício opcional — é um imperativo estratégico. O nosso programa integrado actua em 3 fases com indicadores e ROI mensuráveis.</p>
      <div class="phase-nav">
        <div class="pn on" onclick="SP(this,0)"><div class="pn-dot"></div><span class="pn-label">Fase 1 — Diagnóstico e Prevenção</span></div>
        <div class="pn" onclick="SP(this,1)"><div class="pn-dot"></div><span class="pn-label">Fase 2 — Intervenção Activa</span></div>
        <div class="pn" onclick="SP(this,2)"><div class="pn-dot"></div><span class="pn-label">Fase 3 — Monitorização Contínua</span></div>
        <div class="pn" onclick="SP(this,3)"><div class="pn-dot"></div><span class="pn-label">Eixo Transversal — Liderança Saudável</span></div>
      </div>
    </div>
    <div class="phases rev" style="transition-delay:.15s">
      <div class="ph op" id="p0">
        <div class="phh" onclick="TP(0)"><div class="phn">01</div><div class="phhd"><h3>Diagnóstico e Prevenção</h3><span>Identificar antes de intervir — o que os dados revelam</span></div><div class="pha">▲</div></div>
        <div class="phb"><div class="phbi">
          <div class="phdur">⏱ Duração: 4–6 semanas</div>
          <p class="phdesc">Antes de qualquer intervenção, fazemos um diagnóstico científico rigoroso — identificando factores de risco, populações vulneráveis e determinantes de bem-estar com dados reais da sua organização.</p>
          <div class="phg">
            <div class="phi"><h4>Riscos psicossociais</h4><p>Identificação de stressores, conflitos, sobrecarga e ambiente tóxico por departamento com mapas de calor</p></div>
            <div class="phi"><h4>Screening de burnout</h4><p>Avaliação anónima com Maslach MBI, GAD-7 e PHQ-9 adaptados ao contexto cultural local</p></div>
            <div class="phi"><h4>Índice de engagement</h4><p>Medição de comprometimento, satisfação e sentido de pertença por equipas, funções e líderes</p></div>
            <div class="phi"><h4>Relatório executivo</h4><p>Mapa de calor organizacional com recomendações de intervenção prioritizada e plano de acção</p></div>
          </div>
        </div></div>
      </div>
      <div class="ph" id="p1">
        <div class="phh" onclick="TP(1)"><div class="phn">02</div><div class="phhd"><h3>Intervenção Activa</h3><span>Programas terapêuticos e formativos dirigidos</span></div><div class="pha">▼</div></div>
        <div class="phb"><div class="phbi">
          <div class="phdur">⏱ Duração: 2–6 meses</div>
          <p class="phdesc">Com base nos dados do diagnóstico, activamos intervenções personalizadas em múltiplos níveis — individual, de equipa e organizacional — com acompanhamento clínico e formativo simultâneo e continuado.</p>
          <div class="phg">
            <div class="phi"><h4>Psicoterapia breve individual</h4><p>Sessões confidenciais de apoio psicológico para colaboradores identificados em risco elevado</p></div>
            <div class="phi"><h4>Workshops de regulação emocional</h4><p>Programas práticos de gestão do stress, resiliência e equilíbrio trabalho-vida pessoal</p></div>
            <div class="phi"><h4>Mediação de conflitos</h4><p>Intervenção psicológica profissional em tensões interpessoais e dinâmicas de equipa disfuncionais</p></div>
            <div class="phi"><h4>Suporte a gestores</h4><p>Capacitação de líderes para identificar, apoiar e encaminhar colaboradores em sofrimento</p></div>
          </div>
        </div></div>
      </div>
      <div class="ph" id="p2">
        <div class="phh" onclick="TP(2)"><div class="phn">03</div><div class="phhd"><h3>Monitorização Contínua</h3><span>Resultados mensuráveis e sustentáveis a longo prazo</span></div><div class="pha">▼</div></div>
        <div class="phb"><div class="phbi">
          <div class="phdur">⏱ Ciclos de 6 meses — processo contínuo</div>
          <p class="phdesc">A saúde organizacional não é um projecto com fim — é um processo contínuo. Implementamos sistemas que garantem que os ganhos se mantêm e que os riscos emergentes são detectados precocemente.</p>
          <div class="phg">
            <div class="phi"><h4>Pulse surveys trimestrais</h4><p>Avaliações de 5 minutos que monitorizam tendências de bem-estar organizacional em tempo real</p></div>
            <div class="phi"><h4>Dashboard executivo</h4><p>Painel com bem-estar, absentismo, turnover e produtividade correlacionados por departamento</p></div>
            <div class="phi"><h4>Relatório anual de ROI</h4><p>Comparação detalhada entre indicadores base e resultados alcançados com o programa</p></div>
            <div class="phi"><h4>Linha de apoio psicológico</h4><p>Acesso permanente a psicólogo de plantão para situações de crise e apoio urgente</p></div>
          </div>
        </div></div>
      </div>
      <div class="ph" id="p3">
        <div class="phh" onclick="TP(3)"><div class="phn">↗</div><div class="phhd"><h3>Liderança Saudável</h3><span>Eixo permanente — o líder determina o clima da equipa</span></div><div class="pha">▼</div></div>
        <div class="phb"><div class="phbi">
          <div class="phdur" style="background:var(--o-lt);color:var(--o)">⚡ Eixo permanente — integrado em todas as fases</div>
          <p class="phdesc">O comportamento dos líderes explica até 70% da variância no bem-estar das equipas. Por isso, tratamos a liderança saudável como eixo central e permanente, não como módulo opcional.</p>
          <div class="phg">
            <div class="phi" style="border-left-color:var(--o)"><h4>Avaliação 360° de liderança</h4><p>Diagnóstico com feedback de subordinados, pares e superiores com instrumentos validados</p></div>
            <div class="phi" style="border-left-color:var(--o)"><h4>Coaching executivo individual</h4><p>Acompanhamento mensal para mudança comportamental efectiva e duradoura dos líderes</p></div>
            <div class="phi" style="border-left-color:var(--o)"><h4>Workshop de liderança compassiva</h4><p>Escuta activa, psicologia positiva, segurança psicológica e feedback construtivo</p></div>
            <div class="phi" style="border-left-color:var(--o)"><h4>Comunidade de prática</h4><p>Grupos de reflexão entre líderes para partilha de desafios e desenvolvimento de soluções</p></div>
          </div>
        </div></div>
      </div>
    </div>
  </div>
</section>

<!-- SERVIÇOS -->
<section id="sv">
  <div class="shd rev">
    <div class="label">Serviços complementares</div>
    <h2>Capacidades <em>completas</em></h2>
    <p class="sub">Para além das especialidades centrais, oferecemos um espectro completo de serviços de psicologia organizacional.</p>
  </div>
  <div class="sg rev" style="transition-delay:.1s">
    <div class="sc"><div class="sc-no">01</div><div class="sc-ic">🎓</div><h3>Formação Certificada</h3><p>Programas presenciais e online em inteligência emocional, comunicação assertiva, gestão de conflitos e desenvolvimento de líderes. Certificados reconhecidos internacionalmente.</p><div class="stags"><span class="stag">Presencial</span><span class="stag">Online</span><span class="stag">Certificado</span></div></div>
    <div class="sc"><div class="sc-no">02</div><div class="sc-ic">🤝</div><h3>Consultoria de RH Estratégico</h3><p>Concepção de sistemas de gestão de desempenho, políticas de bem-estar, estruturação de carreiras e retenção de talentos baseada em dados científicos e evidências.</p><div class="stags"><span class="stag">Estratégia</span><span class="stag">Políticas</span><span class="stag">Retenção</span></div></div>
    <div class="sc"><div class="sc-no">03</div><div class="sc-ic">🔄</div><h3>Gestão da Mudança</h3><p>Acompanhamento psicológico de reestruturações, fusões e transformações organizacionais que afectam profundamente o comportamento e o desempenho das pessoas.</p><div class="stags"><span class="stag">Reestruturação</span><span class="stag">Fusões</span><span class="stag">Transformação</span></div></div>
    <div class="sc"><div class="sc-no">04</div><div class="sc-ic">🛡️</div><h3>Psicoterapia Executiva</h3><p>Acompanhamento individual e confidencial para executivos: pressão, síndrome do impostor, transições de carreira e alta performance sustentável sem custo pessoal elevado.</p><div class="stags"><span class="stag">Confidencial</span><span class="stag">Executivos</span><span class="stag">Individual</span></div></div>
    <div class="sc"><div class="sc-no">05</div><div class="sc-ic">🌐</div><h3>Integração Multicultural</h3><p>Programas para organizações com equipas multinacionais — gestão de diferenças culturais, comunicação intercultural e coesão em equipas diversas no contexto moçambicano.</p><div class="stags"><span class="stag">Multinacional</span><span class="stag">Cultura</span><span class="stag">Coesão</span></div></div>
    <div class="sc"><div class="sc-no">06</div><div class="sc-ic">📋</div><h3>Perícias Técnicas</h3><p>Relatórios psicológicos técnicos para uso judicial, administrativo e regulatório. Perícias no âmbito laboral, saúde ocupacional e processos administrativos.</p><div class="stags"><span class="stag">Judicial</span><span class="stag">Laboral</span><span class="stag">Técnico</span></div></div>
  </div>
</section>

<!-- PROCESSO -->
<section id="proc">
  <div class="shd rev">
    <div class="label w">Metodologia</div>
    <h2 class="wt">Rigor em <em>cada etapa</em></h2>
    <p class="sub wt">Da primeira chamada à entrega do relatório final, cada passo segue protocolos científicos internacionais.</p>
  </div>
  <div class="proc-g rev" style="transition-delay:.1s">
    <div class="ps" data-n="1"><div class="ps-ic">🔍</div><h4>Diagnóstico Inicial</h4><p>Reunião de briefing com a liderança. Sem agenda pré-definida — ouvimos primeiro para compreender o contexto real, os objectivos estratégicos e as necessidades específicas.</p></div>
    <div class="ps" data-n="2"><div class="ps-ic">🗺️</div><h4>Desenho Personalizado</h4><p>Selecção dos instrumentos e metodologias adequadas ao caso. Proposta técnica com cronograma, entregáveis, indicadores de sucesso e orçamento claros e detalhados.</p></div>
    <div class="ps" data-n="3"><div class="ps-ic">⚗️</div><h4>Aplicação Científica</h4><p>Execução por psicólogos certificados. Protocolo rigoroso de ética e confidencialidade. Recolha e análise de dados com metodologia internacionalmente validada.</p></div>
    <div class="ps" data-n="4"><div class="ps-ic">📊</div><h4>Relatório e Acompanhamento</h4><p>Relatório executivo em 48h. Sessão de devolutiva com liderança. Plano de acção com acompanhamento de resultados a 3 e 6 meses incluído.</p></div>
  </div>
</section>

<!-- PORTAL -->
<section id="em">
  <div class="shd rev">
    <div class="label">Portal para organizações</div>
    <h2>Comece com uma <em>conversa</em></h2>
    <p class="sub">Não vendemos pacotes pré-definidos. Começamos por ouvir e compreender a realidade da sua organização.</p>
  </div>
  <div class="pw">
    <div class="rev">
      <p class="pw-desc">O IPNM é o único instituto em Moçambique com foco exclusivo na aplicação rigorosa da psicologia e neurociência às organizações. A nossa vantagem não é apenas o que fazemos — é a profundidade científica com que fazemos.</p>
      <ul class="pbs">
        <li class="pb"><div class="pb-t"><strong>Proposta técnica em 24 horas</strong><span>Após o primeiro contacto, entregamos metodologia, cronograma e orçamento detalhado</span></div></li>
        <li class="pb"><div class="pb-t"><strong>Psicólogo sénior dedicado</strong><span>Cada projecto tem um especialista responsável durante toda a intervenção</span></div></li>
        <li class="pb"><div class="pb-t"><strong>Confidencialidade clínica garantida</strong><span>Dados individuais protegidos por protocolo clínico rigoroso — nunca partilhados</span></div></li>
        <li class="pb"><div class="pb-t"><strong>ROI mensurável com evidências</strong><span>Métricas de impacto (absentismo, turnover, engagement) antes e após intervenção</span></div></li>
      </ul>
    </div>
    <div class="pwf rev" style="transition-delay:.15s">
      <div class="pwf-tit">Solicitar proposta</div>
      <div class="pwf-s">Preencha o formulário. Respondemos em até 24 horas com uma proposta personalizada.</div>
      <div id="fb">
        <div class="frow"><div class="fg"><label>Nome da empresa *</label><input type="text" id="f1" placeholder="Ex: Empresa ABC, Lda."/></div><div class="fg"><label>Sector *</label><select id="f2"><option value="">Seleccionar...</option><option>Banca e Finanças</option><option>Saúde</option><option>Telecomunicações</option><option>Mineração e Energia</option><option>Ensino e Formação</option><option>Governo e ONG</option><option>Comércio e Retalho</option><option>Indústria</option><option>Outro</option></select></div></div>
        <div class="frow"><div class="fg"><label>Responsável *</label><input type="text" id="f3" placeholder="Nome completo"/></div><div class="fg"><label>Cargo</label><input type="text" id="f4" placeholder="Ex: Director de RH"/></div></div>
        <div class="frow"><div class="fg"><label>Email *</label><input type="email" id="f5" placeholder="email@empresa.co.mz"/></div><div class="fg"><label>Telefone</label><input type="tel" id="f6" placeholder="+258 8X XXX XXXX"/></div></div>
        <div class="frow full"><div class="fg"><label>Serviço de interesse *</label><select id="f7"><option value="">Seleccionar serviço...</option><option>Avaliação Psicológica — Recrutamento e Selecção</option><option>Diagnóstico de Saúde Mental Organizacional</option><option>Programa de Saúde Mental (3 fases)</option><option>Formação e Workshops</option><option>Consultoria de RH Estratégico</option><option>Gestão da Mudança Organizacional</option><option>Psicoterapia Executiva Individual</option><option>Não sei ainda — quero aconselhamento</option></select></div></div>
        <div class="frow full"><div class="fg"><label>Dimensão da organização</label><select id="f8"><option value="">Seleccionar...</option><option>Menos de 50 colaboradores</option><option>50 – 200 colaboradores</option><option>200 – 500 colaboradores</option><option>Mais de 500 colaboradores</option></select></div></div>
        <div class="frow full"><div class="fg"><label>Descreva o desafio</label><textarea id="f9" placeholder="Conte-nos o contexto, o desafio que enfrentam e o que esperam alcançar..."></textarea></div></div>
        <button class="btn-f" onclick="SF()">Enviar pedido →</button>
      </div>
      <div id="fok"><div class="fi">✅</div><h4>Pedido recebido!</h4><p>Entramos em contacto em até <strong style="color:#fff">24 horas</strong> com uma proposta personalizada.</p></div>
    </div>
  </div>
</section>

<!-- CONTEÚDOS -->
<section id="ct">
  <div class="shd rev">
    <div class="label">Conhecimento</div>
    <h2>Conteúdos <em>científicos</em></h2>
    <p class="sub">Artigos e análises produzidos pelos nossos especialistas — gratuitamente para organizações moçambicanas.</p>
  </div>
  <div class="afrow rev"><button class="af on" onclick="FA(this,'all')">Todos</button><button class="af" onclick="FA(this,'neuro')">Neurociência</button><button class="af" onclick="FA(this,'lider')">Liderança</button><button class="af" onclick="FA(this,'saude')">Saúde Mental</button><button class="af" onclick="FA(this,'rh')">Avaliação</button></div>
  <div class="ag" id="ag">
    <div class="ac" data-c="neuro"><div class="ath atp">🧪<span class="acat">Neurociência</span></div><div class="ab"><div class="am"><span>12 Abr 2025</span><span>·</span><span>8 min</span></div><h3>Como o cortisol destrói a decisão dos gestores</h3><p>O stress crónico compromete o córtex pré-frontal. O que os dados mostram sobre executivos moçambicanos.</p><span class="alink">Ler artigo →</span></div></div>
    <div class="ac" data-c="lider"><div class="ath ato">💡<span class="acat">Liderança</span></div><div class="ab"><div class="am"><span>5 Abr 2025</span><span>·</span><span>6 min</span></div><h3>Inteligência emocional em líderes africanos: o modelo que o ocidente ignora</h3><p>Por que os modelos ocidentais falham em Moçambique e que adaptações são necessárias.</p><span class="alink">Ler artigo →</span></div></div>
    <div class="ac" data-c="saude"><div class="ath atg">🌱<span class="acat">Saúde Mental</span></div><div class="ab"><div class="am"><span>28 Mar 2025</span><span>·</span><span>10 min</span></div><h3>43% dos executivos moçambicanos têm burnout grave e não sabem</h3><p>Estudo exclusivo IPNM com 200 profissionais revela padrões preocupantes e ignorados.</p><span class="alink">Ler artigo →</span></div></div>
    <div class="ac" data-c="rh"><div class="ath atd" style="color:#fff">📋<span class="acat">Avaliação</span></div><div class="ab"><div class="am"><span>20 Mar 2025</span><span>·</span><span>7 min</span></div><h3>55% das contratações falham. A avaliação psicológica muda isso.</h3><p>Entrevistas têm 14% de precisão. Psicometria validada chega a 76%. O custo desta diferença.</p><span class="alink">Ler artigo →</span></div></div>
    <div class="ac" data-c="neuro"><div class="ath atp" style="background:linear-gradient(135deg,#EEEAFD,#AFA9EC)">🔬<span class="acat">Neurociência</span></div><div class="ab"><div class="am"><span>14 Mar 2025</span><span>·</span><span>9 min</span></div><h3>Neuroplasticidade: a ciência de aprender a liderar em adultos</h3><p>A crença de que líderes nascem feitos é neurocientemente falsa. O que o cérebro adulto pode mudar.</p><span class="alink">Ler artigo →</span></div></div>
    <div class="ac" data-c="saude"><div class="ath ato" style="background:linear-gradient(135deg,#FDF0E8,#F5B88A)">🛡️<span class="acat">Saúde Mental</span></div><div class="ab"><div class="am"><span>6 Mar 2025</span><span>·</span><span>6 min</span></div><h3>Segurança psicológica: como medir e multiplicar a inovação</h3><p>Organizações com alta segurança psicológica têm 3× mais inovação. Como o IPNM mede este indicador.</p><span class="alink">Ler artigo →</span></div></div>
  </div>
</section>

<!-- EQUIPA -->
<section id="eq">
  <div class="shd rev">
    <div class="label w">A nossa equipa</div>
    <h2 class="wt">Especialistas <em>comprometidos</em><br/>com Moçambique</h2>
    <p class="sub wt">Psicólogos com formação nacional e internacional, dedicados ao desenvolvimento do país.</p>
  </div>
  <div class="tmg rev" style="transition-delay:.1s">
    <div class="tmc"><div class="tmt">👩‍⚕️</div><div class="tmb"><h4>Dra. Esperança Nhantumbo</h4><div class="tmr">Directora Clínica</div><p>PhD em Neurociência pela Universidade de Lisboa. 15 anos em psicologia organizacional em contexto africano.</p></div></div>
    <div class="tmc"><div class="tmt">👨‍💼</div><div class="tmb"><h4>Dr. Carlos Bila</h4><div class="tmr">Consultor Sénior</div><p>Especialista em avaliação psicológica. Certificado em OPQ32 e EQ-i 2.0. Formação pela London Business School.</p></div></div>
    <div class="tmc"><div class="tmt">👩‍🔬</div><div class="tmb"><h4>Dra. Fátima Cossa</h4><div class="tmr">Saúde Mental Organizacional</div><p>Mestre em Psicologia da Saúde. Especialista em burnout, stress ocupacional e programas de bem-estar.</p></div></div>
    <div class="tmc"><div class="tmt">👨‍🎓</div><div class="tmb"><h4>Dr. Silvério Machava</h4><div class="tmr">Neurociências Aplicadas</div><p>Neurocientista. Modelos preditivos de desempenho e tecnologias cognitivas no ambiente empresarial.</p></div></div>
  </div>
</section>

<!-- TESTEMUNHOS -->
<section id="ts">
  <div class="shd rev">
    <div class="label">Testemunhos</div>
    <h2>Resultados que <em>falam</em></h2>
  </div>
  <div class="tsg">
    <div class="tsk rev" style="transition-delay:.05s"><div class="stars">★★★★★</div><div class="qm">"</div><p>A avaliação neuropsicológica revelou dinâmicas que nunca identificaríamos sozinhos. O relatório mudou as nossas decisões de promoção e os resultados foram imediatos.</p><div class="ta"><div class="tav">MM</div><div class="tai"><strong>Maria Matusse</strong><span>Directora de RH · Banco de Moçambique</span></div></div></div>
    <div class="tsk rev" style="transition-delay:.1s"><div class="stars">★★★★★</div><div class="qm">"</div><p>Após três más contratações consecutivas, contratámos o IPNM. A avaliação profunda transformou o nosso processo. Em 2 anos, zero contratações falhadas.</p><div class="ta"><div class="tav">JM</div><div class="tai"><strong>Jorge Mondlane</strong><span>CEO · Telecomunicações MZ</span></div></div></div>
    <div class="tsk rev" style="transition-delay:.15s"><div class="stars">★★★★★</div><div class="qm">"</div><p>O programa de saúde mental reduziu o nosso absentismo em 31% em 6 meses. O que parecia intangível tornou-se o investimento com melhor ROI do ano.</p><div class="ta"><div class="tav">AP</div><div class="tai"><strong>Ana Paula Sitoe</strong><span>Gestora de Talentos · Moza Banco</span></div></div></div>
  </div>
</section>

<!-- CONTACTO -->
<section id="ctc">
  <div class="shd rev">
    <div class="label w">Contacto</div>
    <h2 class="wt">Estamos em <em>Maputo</em></h2>
    <p class="sub wt">Fale directamente com a nossa equipa. Respondemos em até 24 horas.</p>
  </div>
  <div class="cg">
    <div class="ccs rev">
      <div class="cc"><div class="cci">📍</div><div><h4>Endereço</h4><p>Av. 24 de Julho, Maputo, Moçambique</p></div></div>
      <div class="cc"><div class="cci">📞</div><div><h4>Telefone / WhatsApp</h4><p>+258 84 XXX XXXX</p></div></div>
      <div class="cc"><div class="cci">✉️</div><div><h4>Email</h4><p>geral@ipnm.co.mz</p></div></div>
      <div class="cc"><div class="cci">🕐</div><div><h4>Horário</h4><p>Segunda a Sexta, 08h00 – 17h30</p></div></div>
    </div>
    <div class="rev" style="transition-delay:.15s">
      <div class="cmap"><div class="ci">🗺️</div><p>Instituto de Psicologia e Neurociências de Moçambique<br/>Maputo, Moçambique</p><a href="https://maps.google.com/?q=Maputo,Mozambique" target="_blank" class="mbtn">Abrir no Google Maps →</a></div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <div class="ft">
    <div><div class="fl"><img src="logo.png" alt="IPNM" onerror="this.style.display='none'"/><span class="fl-n">IPNM</span></div><p class="fb-b">Instituto de Psicologia e Neurociências de Moçambique. Ciência do comportamento ao serviço das organizações desde 2014.</p></div>
    <div class="fc"><h5>Serviços</h5><ul><li><a href="#av">Avaliação Psicológica</a></li><li><a href="#sm">Saúde Mental</a></li><li><a href="#sv">Formação</a></li><li><a href="#sv">Consultoria RH</a></li><li><a href="#sv">Neurociência</a></li></ul></div>
    <div class="fc"><h5>Instituto</h5><ul><li><a href="#dif">Sobre o IPNM</a></li><li><a href="#eq">A nossa equipa</a></li><li><a href="#proc">Metodologia</a></li><li><a href="#ts">Casos de sucesso</a></li></ul></div>
    <div class="fc"><h5>Recursos</h5><ul><li><a href="#ct">Artigos</a></li><li><a href="#em">Portal empresas</a></li><li><a href="#ctc">Contacto</a></li><li><a href="#">Privacidade</a></li></ul></div>
  </div>
  <div class="fbot"><p>© 2025 Instituto de Psicologia e Neurociências de Moçambique. Todos os direitos reservados.</p><div class="socs"><div class="soc">f</div><div class="soc">in</div><div class="soc">ig</div><div class="soc">w</div></div></div>
</footer>

<script>
const nav=document.getElementById('nav');
const LS=['dif','sv','sm','em','ct','ts'];
function UN(){const sy=window.scrollY;let ol=false;LS.forEach(id=>{const el=document.getElementById(id);if(!el)return;const t=el.offsetTop-75,b=t+el.offsetHeight;if(sy>=t&&sy<b)ol=true});nav.classList.toggle('lgt',ol)}
window.addEventListener('scroll',UN);UN();
function MM(){const m=document.getElementById('mob');m.style.display=m.style.display==='none'?'block':'none'}
const rs=document.querySelectorAll('.rev');
new IntersectionObserver(e=>{e.forEach(x=>{if(x.isIntersecting){x.target.classList.add('in')}})},{threshold:.07,rootMargin:'0px 0px -28px 0px'}).observe
const ro=new IntersectionObserver(e=>{e.forEach(x=>{if(x.isIntersecting){x.target.classList.add('in')}})},{threshold:.07,rootMargin:'0px 0px -28px 0px'});
rs.forEach(r=>ro.observe(r));
function TP(n){const p=document.getElementById('p'+n),o=p.classList.contains('op');document.querySelectorAll('.ph').forEach(x=>{x.classList.remove('op');x.querySelector('.pha').textContent='▼'});if(!o){p.classList.add('op');p.querySelector('.pha').textContent='▲'}}
function SP(el,n){document.querySelectorAll('.pn').forEach(i=>i.classList.remove('on'));el.classList.add('on');document.querySelectorAll('.ph').forEach(x=>{x.classList.remove('op');x.querySelector('.pha').textContent='▼'});const t=document.getElementById('p'+n);t.classList.add('op');t.querySelector('.pha').textContent='▲';setTimeout(()=>t.scrollIntoView({behavior:'smooth',block:'nearest'}),50)}
function FA(btn,cat){document.querySelectorAll('.af').forEach(b=>b.classList.remove('on'));btn.classList.add('on');document.querySelectorAll('.ac').forEach(c=>{c.style.display=(cat==='all'||c.dataset.c===cat)?'block':'none'})}
function SF(){const e1=document.getElementById('f1').value.trim(),e5=document.getElementById('f5').value.trim(),e7=document.getElementById('f7').value;if(!e1||!e5||!e7){alert('Por favor preencha: Empresa, Email e Serviço.');return}document.getElementById('fb').style.display='none';document.getElementById('fok').style.display='block'}
</script>
</body>
</html>
