<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Hello Doctor — Redesign</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,500;9..144,600;9..144,700&family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
<style>
  :root{
    --teal-900:#063e3a;
    --teal-700:#0f6b61;
    --teal-600:#129e8e;
    --teal-500:#1bb6a4;
    --teal-400:#52d9c6;
    --teal-100:#e6f9f5;
    --teal-50:#f4fdfb;
    --sky-500:#4f8ef7;
    --sky-100:#eaf1ff;
    --amber-500:#f0a93a;
    --coral-500:#ef6a5d;
    --ink-900:#11211d;
    --ink-700:#33473f;
    --ink-500:#5e766e;
    --paper:#ffffff;
    --line:#e1ece8;
    --radius-lg:20px;
    --radius-md:14px;
    --radius-sm:10px;
    --shadow:0 18px 40px -18px rgba(6,62,58,.25);
    --font-display:'Fraunces',serif;
    --font-body:'Inter',sans-serif;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    font-family:var(--font-body);
    color:var(--ink-900);
    background:var(--paper);
    -webkit-font-smoothing:antialiased;
  }
  h1,h2,h3,h4{font-family:var(--font-display);margin:0;font-weight:600;color:var(--teal-900);}
  p{margin:0;color:var(--ink-500);line-height:1.6;}
  img{max-width:100%;display:block;}
  a{text-decoration:none;color:inherit;}
  button{font-family:var(--font-body);cursor:pointer;border:none;background:none;}
  .container{max-width:1180px;margin:0 auto;padding:0 24px;}
  .eyebrow{
    text-transform:uppercase;letter-spacing:.12em;font-size:12px;font-weight:700;
    color:var(--teal-600);margin-bottom:10px;display:block;
  }
  .btn{
    display:inline-flex;align-items:center;justify-content:center;gap:8px;
    padding:13px 24px;border-radius:999px;font-weight:600;font-size:14.5px;
    transition:transform .15s ease, box-shadow .15s ease, background .15s ease;
    white-space:nowrap;
  }
  .btn:active{transform:scale(.97);}
  .btn-primary{background:var(--teal-600);color:#fff;box-shadow:0 12px 24px -10px rgba(18,158,142,.55);}
  .btn-primary:hover{background:var(--teal-700);}
  .btn-outline{background:#fff;color:var(--teal-700);border:1.5px solid var(--teal-500);}
  .btn-outline:hover{background:var(--teal-50);}
  .btn-ghost{background:var(--teal-100);color:var(--teal-700);}
  .btn-ghost:hover{background:var(--teal-400);color:#fff;}
  .btn-sm{padding:9px 16px;font-size:13px;}
  .btn-danger-outline{background:#fff;color:var(--coral-500);border:1.5px solid #f3c8c2;}
  .btn-danger-outline:hover{background:#fff3f1;}
  .btn[disabled]{opacity:.45;cursor:not-allowed;}

  /* ===== NAV ===== */
  .nav{
    position:sticky;top:0;z-index:60;background:rgba(255,255,255,.92);backdrop-filter:blur(10px);
    border-bottom:1px solid var(--line);
  }
  .nav-row{display:flex;align-items:center;justify-content:space-between;height:78px;}
  .logo{font-family:var(--font-display);font-size:23px;font-weight:700;color:var(--teal-900);}
  .logo span{color:var(--teal-500);}
  .nav-links{display:flex;gap:30px;align-items:center;}
  .nav-link{font-size:14.5px;font-weight:600;color:var(--ink-700);padding:8px 4px;border-bottom:2px solid transparent;}
  .nav-link.active{color:var(--teal-700);border-bottom-color:var(--teal-500);}
  .nav-right{display:flex;align-items:center;gap:14px;}
  .icon-btn{
    width:42px;height:42px;border-radius:50%;background:var(--teal-50);display:flex;align-items:center;justify-content:center;
    color:var(--teal-700);position:relative;border:1px solid var(--line);
  }
  .icon-btn:hover{background:var(--teal-100);}
  .dot-badge{position:absolute;top:6px;right:7px;width:8px;height:8px;border-radius:50%;background:var(--coral-500);border:2px solid #fff;}
  .avatar{
    width:42px;height:42px;border-radius:50%;display:flex;align-items:center;justify-content:center;
    font-weight:700;color:#fff;font-size:14px;background:linear-gradient(135deg,var(--teal-500),var(--sky-500));
  }
  @media(max-width:860px){.nav-links{display:none;}}

  /* ===== PAGE WRAP ===== */
  .page{display:none;}
  .page.is-active{display:block;}

  /* ===== HERO ===== */
  .hero{background:linear-gradient(180deg,var(--teal-50) 0%, #fff 78%);padding:64px 0 30px;}
  .hero-grid{display:grid;grid-template-columns:1.05fr .95fr;gap:50px;align-items:center;}
  .hero h1{font-size:44px;line-height:1.14;letter-spacing:-.01em;}
  .hero h1 em{font-style:normal;color:var(--teal-500);}
  .hero p.lead{margin-top:16px;font-size:16.5px;max-width:460px;}
  .hero-ctas{display:flex;gap:14px;margin-top:28px;flex-wrap:wrap;}
  .trustline{display:flex;gap:22px;margin-top:30px;flex-wrap:wrap;}
  .trustline div{display:flex;align-items:center;gap:8px;font-size:13.5px;font-weight:600;color:var(--ink-700);}
  .trustline svg{flex-shrink:0;}

  .hero-art{position:relative;height:420px;}
  .blob{
    position:absolute;inset:0;border-radius:46% 54% 58% 42% / 48% 44% 56% 52%;
    background:linear-gradient(150deg,var(--teal-400),var(--teal-600));opacity:.9;
  }
  .float-card{
    position:absolute;background:#fff;border-radius:var(--radius-md);box-shadow:var(--shadow);
    padding:14px 16px;display:flex;align-items:center;gap:10px;border:1px solid var(--line);
  }
  .fc-confirm{top:18px;left:6px;width:240px;}
  .fc-doctor{bottom:26px;right:0;width:220px;}
  .fc-rating{bottom:130px;left:-10px;width:150px;}
  .fc-icon{width:38px;height:38px;border-radius:11px;display:flex;align-items:center;justify-content:center;flex-shrink:0;}
  .fc-confirm .fc-icon{background:var(--teal-100);color:var(--teal-600);}
  .fc-doctor .fc-icon{background:var(--sky-100);color:var(--sky-500);}
  .fc-rating .fc-icon{background:#fff3e2;color:var(--amber-500);}
  .fc-title{font-size:13px;font-weight:700;color:var(--ink-900);}
  .fc-sub{font-size:11.5px;color:var(--ink-500);margin-top:1px;}
  @media(max-width:900px){.hero-grid{grid-template-columns:1fr;} .hero-art{height:300px;margin-top:10px;} .hero h1{font-size:34px;}}

  /* ===== SECTION HEAD ===== */
  .section{padding:64px 0;}
  .section-head{display:flex;justify-content:space-between;align-items:flex-end;margin-bottom:30px;flex-wrap:wrap;gap:14px;}
  .section-head h2{font-size:30px;}
  .section-head p{max-width:480px;margin-top:8px;}

  /* ===== STEPPER (signature element) ===== */
  .stepper-wrap{margin-top:-58px;position:relative;z-index:5;}
  .stepper-card{
    background:#fff;border-radius:var(--radius-lg);box-shadow:0 30px 60px -24px rgba(6,62,58,.28);
    border:1px solid var(--line);overflow:hidden;
  }
  .stepper-head{padding:26px 30px 0;}
  .stepper-titles{display:flex;justify-content:space-between;gap:8px;}
  .stepper-titles .stp{flex:1;text-align:center;font-size:12.5px;font-weight:700;color:var(--ink-500);position:relative;padding-bottom:18px;}
  .stepper-titles .stp.done,.stepper-titles .stp.now{color:var(--teal-700);}
  .stepper-titles .stp .num{
    width:26px;height:26px;border-radius:50%;background:var(--teal-100);color:var(--teal-700);
    display:inline-flex;align-items:center;justify-content:center;font-size:12px;margin-right:6px;font-weight:800;
  }
  .stepper-titles .stp.now .num,.stepper-titles .stp.done .num{background:var(--teal-600);color:#fff;}
  .progress-track{height:4px;background:var(--teal-100);margin:0 30px;border-radius:4px;overflow:hidden;}
  .progress-fill{height:100%;width:25%;background:var(--teal-500);transition:width .35s ease;}
  .step-body{padding:30px;}
  .step-panel{display:none;}
  .step-panel.active{display:block;}
  .field-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px;}
  .field label{font-size:12.5px;font-weight:700;color:var(--ink-700);margin-bottom:7px;display:block;}
  .field select,.field input{
    width:100%;padding:13px 14px;border-radius:var(--radius-sm);border:1.5px solid var(--line);
    font-size:14px;font-family:var(--font-body);color:var(--ink-900);background:#fbfdfc;
  }
  .field select:focus,.field input:focus{outline:2px solid var(--teal-400);border-color:var(--teal-500);}
  .visit-toggle{display:flex;gap:10px;}
  .visit-toggle button{
    flex:1;padding:13px;border-radius:var(--radius-sm);border:1.5px solid var(--line);font-weight:600;font-size:13.5px;
    color:var(--ink-700);background:#fbfdfc;display:flex;align-items:center;justify-content:center;gap:7px;
  }
  .visit-toggle button.sel{border-color:var(--teal-500);background:var(--teal-100);color:var(--teal-700);}
  @media(max-width:760px){.field-grid{grid-template-columns:1fr;}}

  .step-actions{display:flex;justify-content:space-between;margin-top:26px;}

  /* mini doctor pick list inside step 2 */
  .pick-list{display:flex;flex-direction:column;gap:12px;max-height:380px;overflow:auto;}
  .pick-row{
    display:flex;align-items:center;gap:14px;border:1.5px solid var(--line);border-radius:var(--radius-md);
    padding:14px 16px;cursor:pointer;
  }
  .pick-row.sel{border-color:var(--teal-500);background:var(--teal-50);}
  .pick-row .meta{flex:1;}
  .pick-row .name{font-weight:700;font-size:14.5px;color:var(--ink-900);}
  .pick-row .sub{font-size:12.5px;color:var(--ink-500);margin-top:2px;}
  .slot-chip{font-size:11.5px;font-weight:700;color:var(--teal-700);background:var(--teal-100);padding:5px 10px;border-radius:999px;}

  /* calendar */
  .day-strip{display:flex;gap:10px;overflow-x:auto;padding-bottom:6px;}
  .day-chip{
    min-width:64px;text-align:center;padding:12px 8px;border-radius:var(--radius-sm);border:1.5px solid var(--line);
    cursor:pointer;flex-shrink:0;
  }
  .day-chip .dow{font-size:11px;font-weight:700;color:var(--ink-500);}
  .day-chip .dnum{font-size:18px;font-weight:800;color:var(--ink-900);margin-top:4px;font-family:var(--font-display);}
  .day-chip.sel{border-color:var(--teal-500);background:var(--teal-600);}
  .day-chip.sel .dow,.day-chip.sel .dnum{color:#fff;}
  .slot-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:10px;margin-top:18px;}
  .slot-btn{padding:11px 6px;border-radius:var(--radius-sm);border:1.5px solid var(--line);font-weight:600;font-size:13.5px;color:var(--ink-700);background:#fbfdfc;}
  .slot-btn.sel{border-color:var(--teal-500);background:var(--teal-600);color:#fff;}
  .slot-btn[disabled]{color:#c3cdc9;text-decoration:line-through;background:#f5f7f6;}
  @media(max-width:520px){.slot-grid{grid-template-columns:repeat(3,1fr);}}

  .summary-card{background:var(--teal-50);border:1.5px dashed var(--teal-400);border-radius:var(--radius-md);padding:18px 20px;margin-bottom:20px;}
  .summary-row{display:flex;justify-content:space-between;font-size:13.5px;padding:6px 0;border-bottom:1px solid #d9efe9;}
  .summary-row:last-child{border-bottom:none;font-weight:700;color:var(--teal-700);}
  .success-box{text-align:center;padding:30px 10px;}
  .success-box .ic{
    width:64px;height:64px;border-radius:50%;background:var(--teal-100);color:var(--teal-600);
    display:flex;align-items:center;justify-content:center;margin:0 auto 18px;
  }
  .success-actions{display:flex;justify-content:center;gap:12px;margin-top:22px;flex-wrap:wrap;}

  /* ===== TRUST STRIP ===== */
  .trust-strip{background:var(--teal-900);padding:26px 0;}
  .trust-grid{display:flex;justify-content:space-between;flex-wrap:wrap;gap:18px;}
  .trust-item{display:flex;align-items:center;gap:10px;color:#fff;font-size:13.5px;font-weight:600;flex:1;min-width:220px;}
  .trust-item svg{color:var(--teal-400);flex-shrink:0;}

  /* ===== DOCTOR CARDS ===== */
  .doc-scroll{display:flex;gap:20px;overflow-x:auto;padding-bottom:10px;}
  .doc-card{
    min-width:262px;background:#fff;border:1.5px solid var(--line);border-radius:var(--radius-lg);padding:22px;
    flex-shrink:0;
  }
  .doc-top{display:flex;gap:14px;align-items:center;}
  .doc-avatar{width:58px;height:58px;border-radius:50%;flex-shrink:0;display:flex;align-items:center;justify-content:center;color:#fff;font-weight:800;font-size:18px;font-family:var(--font-display);}
  .doc-name{font-weight:700;font-size:15.5px;color:var(--ink-900);}
  .doc-rating{font-size:12.5px;color:var(--amber-500);font-weight:700;margin-top:2px;}
  .doc-tags{display:flex;gap:8px;margin:14px 0 10px;flex-wrap:wrap;}
  .tag{font-size:11.5px;font-weight:700;padding:5px 10px;border-radius:999px;background:var(--teal-100);color:var(--teal-700);}
  .tag.loc{background:var(--sky-100);color:var(--sky-500);}
  .doc-next{font-size:12.5px;color:var(--ink-500);margin-bottom:14px;}
  .doc-next b{color:var(--teal-700);}
  .doc-btns{display:flex;gap:8px;}
  .doc-btns .btn{flex:1;padding:10px;font-size:12.5px;}

  /* ===== HOW IT WORKS ===== */
  .how-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:24px;}
  .how-card{background:var(--teal-50);border-radius:var(--radius-lg);padding:26px;}
  .how-card .num{font-family:var(--font-display);font-size:34px;color:var(--teal-400);font-weight:700;}
  .how-card h4{font-size:17px;margin-top:6px;}
  .how-card p{margin-top:8px;font-size:13.5px;}
  @media(max-width:800px){.how-grid{grid-template-columns:1fr;}}

  /* ===== CLINICS ===== */
  .clinic-band{background:var(--teal-700);border-radius:28px;padding:46px 40px;color:#fff;}
  .clinic-band h2{color:#fff;}
  .clinic-band p{color:#cfe9e3;}
  .clinic-grid{display:grid;grid-template-columns:repeat(5,1fr);gap:16px;margin-top:30px;}
  .clinic-tile{background:rgba(255,255,255,.08);border:1px solid rgba(255,255,255,.18);border-radius:var(--radius-md);padding:20px 12px;text-align:center;}
  .clinic-tile svg{color:#fff;margin-bottom:8px;}
  .clinic-tile span{font-size:12px;font-weight:700;color:#e8f6f2;}
  @media(max-width:860px){.clinic-grid{grid-template-columns:repeat(2,1fr);}}

  /* ===== CHAT WIDGET ===== */
  .chat-fab{
    position:fixed;bottom:24px;right:24px;width:60px;height:60px;border-radius:50%;background:var(--teal-600);
    color:#fff;display:flex;align-items:center;justify-content:center;box-shadow:0 16px 30px -10px rgba(18,158,142,.6);
    z-index:90;
  }
  .chat-panel{
    position:fixed;bottom:96px;right:24px;width:320px;max-height:440px;background:#fff;border-radius:18px;
    box-shadow:0 30px 60px -20px rgba(6,62,58,.4);border:1px solid var(--line);display:none;flex-direction:column;z-index:90;overflow:hidden;
  }
  .chat-panel.open{display:flex;}
  .chat-head{background:var(--teal-600);color:#fff;padding:16px 18px;}
  .chat-head .t{font-weight:700;font-size:14.5px;}
  .chat-head .s{font-size:11.5px;color:#d6f3ee;margin-top:2px;}
  .chat-log{flex:1;padding:14px;overflow-y:auto;display:flex;flex-direction:column;gap:10px;font-size:13px;max-height:230px;}
  .bubble{max-width:84%;padding:9px 13px;border-radius:14px;line-height:1.4;}
  .bubble.bot{background:var(--teal-50);color:var(--ink-900);align-self:flex-start;}
  .bubble.user{background:var(--teal-600);color:#fff;align-self:flex-end;}
  .quick-replies{padding:12px 14px;border-top:1px solid var(--line);display:flex;flex-direction:column;gap:7px;}
  .qr-btn{text-align:left;font-size:12.5px;font-weight:600;color:var(--teal-700);background:var(--teal-50);padding:9px 12px;border-radius:10px;}
  .qr-btn:hover{background:var(--teal-100);}

  /* ===== DRAWER (doctor profile) ===== */
  .overlay{position:fixed;inset:0;background:rgba(6,30,28,.45);z-index:100;display:none;}
  .overlay.open{display:block;}
  .drawer{
    position:fixed;top:0;right:0;height:100%;width:420px;max-width:92vw;background:#fff;z-index:101;
    transform:translateX(100%);transition:transform .3s ease;overflow-y:auto;
  }
  .drawer.open{transform:translateX(0);}
  .drawer-head{padding:26px 26px 0;display:flex;justify-content:space-between;align-items:flex-start;}
  .drawer-close{width:34px;height:34px;border-radius:50%;background:var(--teal-50);display:flex;align-items:center;justify-content:center;color:var(--ink-700);}
  .drawer-body{padding:20px 26px 36px;}
  .drawer-avatar{width:74px;height:74px;border-radius:20px;display:flex;align-items:center;justify-content:center;color:#fff;font-size:24px;font-weight:800;font-family:var(--font-display);margin-bottom:14px;}
  .drawer-tabs{display:flex;gap:6px;background:var(--teal-50);border-radius:999px;padding:4px;margin:18px 0;}
  .dtab{flex:1;text-align:center;padding:9px;border-radius:999px;font-size:12.5px;font-weight:700;color:var(--ink-500);}
  .dtab.active{background:#fff;color:var(--teal-700);box-shadow:0 4px 10px -4px rgba(0,0,0,.15);}
  .dtab-panel{display:none;}
  .dtab-panel.active{display:block;}
  .review-row{border-bottom:1px solid var(--line);padding:14px 0;}
  .review-row:last-child{border-bottom:none;}
  .review-top{display:flex;justify-content:space-between;font-size:13px;font-weight:700;}
  .review-stars{color:var(--amber-500);font-size:12px;margin-top:3px;}
  .review-text{font-size:13px;color:var(--ink-500);margin-top:6px;}
  .fee-row{display:flex;justify-content:space-between;align-items:center;background:var(--teal-50);border-radius:var(--radius-md);padding:14px 16px;margin:16px 0;}
  .fee-row .amt{font-family:var(--font-display);font-size:20px;color:var(--teal-700);font-weight:700;}

  /* ===== DASHBOARD ===== */
  .dash-grid{display:grid;grid-template-columns:1.4fr .9fr;gap:26px;}
  .dash-card{background:#fff;border:1.5px solid var(--line);border-radius:var(--radius-lg);padding:24px;margin-bottom:22px;}
  .dash-card h3{font-size:17px;margin-bottom:14px;}
  .welcome-banner{
    background:linear-gradient(120deg,var(--teal-600),var(--teal-900));border-radius:var(--radius-lg);padding:26px 28px;
    color:#fff;display:flex;justify-content:space-between;align-items:center;margin-bottom:26px;flex-wrap:wrap;gap:14px;
  }
  .welcome-banner h2{color:#fff;font-size:23px;}
  .welcome-banner p{color:#cfe9e3;margin-top:4px;}
  .upcoming-card{border:1.5px solid var(--teal-400);border-radius:var(--radius-md);padding:18px;background:var(--teal-50);}
  .upcoming-top{display:flex;gap:14px;align-items:center;}
  .upcoming-actions{display:flex;gap:8px;margin-top:16px;flex-wrap:wrap;}
  .past-row{display:flex;align-items:center;gap:14px;padding:14px 0;border-bottom:1px solid var(--line);flex-wrap:wrap;}
  .past-row:last-child{border-bottom:none;}
  .past-row .meta{flex:1;min-width:140px;}
  .past-row .acts{display:flex;gap:8px;flex-wrap:wrap;}
  .review-inline{display:none;width:100%;background:var(--teal-50);border-radius:var(--radius-sm);padding:14px;margin-top:10px;}
  .review-inline.open{display:block;}
  .star-pick{display:flex;gap:4px;margin-bottom:10px;}
  .star-pick button{font-size:20px;color:#dbe6e2;}
  .star-pick button.on{color:var(--amber-500);}
  .review-inline textarea{width:100%;border:1.5px solid var(--line);border-radius:8px;padding:9px;font-family:var(--font-body);font-size:13px;resize:vertical;min-height:54px;}
  .toggle-row{display:flex;justify-content:space-between;align-items:center;padding:11px 0;border-bottom:1px solid var(--line);font-size:13.5px;font-weight:600;color:var(--ink-700);}
  .toggle-row:last-child{border-bottom:none;}
  .switch{position:relative;width:42px;height:24px;}
  .switch input{opacity:0;width:0;height:0;}
  .slider-pill{position:absolute;inset:0;background:#dbe6e2;border-radius:999px;transition:.2s;}
  .slider-pill:before{content:"";position:absolute;width:18px;height:18px;left:3px;top:3px;background:#fff;border-radius:50%;transition:.2s;}
  .switch input:checked + .slider-pill{background:var(--teal-500);}
  .switch input:checked + .slider-pill:before{transform:translateX(18px);}
  .health-grid{display:grid;grid-template-columns:1fr 1fr;gap:12px;}
  .health-grid div{background:var(--teal-50);border-radius:10px;padding:12px;}
  .health-grid .l{font-size:11px;font-weight:700;color:var(--teal-700);}
  .health-grid .v{font-size:14px;font-weight:700;color:var(--ink-900);margin-top:3px;}
  @media(max-width:900px){.dash-grid{grid-template-columns:1fr;}}

  /* ===== FOOTER ===== */
  footer{background:var(--teal-900);color:#cfe9e3;padding:54px 0 26px;margin-top:30px;}
  .foot-grid{display:grid;grid-template-columns:1.4fr 1fr 1fr 1.2fr;gap:30px;}
  footer h4{color:#fff;font-size:14.5px;margin-bottom:14px;}
  footer .logo{color:#fff;}
  footer a,footer p{font-size:13.5px;color:#bfded6;display:block;margin-bottom:9px;}
  .foot-bottom{border-top:1px solid rgba(255,255,255,.12);margin-top:34px;padding-top:18px;display:flex;justify-content:space-between;font-size:12.5px;color:#9fc7bd;flex-wrap:wrap;gap:10px;}
  @media(max-width:800px){.foot-grid{grid-template-columns:1fr 1fr;}}
</style>
</head>
<body>

<!-- ===================== NAV ===================== -->
<nav class="nav">
  <div class="container nav-row">
    <div class="logo">Hello <span>doctor</span></div>
    <div class="nav-links">
      <a class="nav-link" data-page="home">Home</a>
      <a class="nav-link" data-page="book">Find &amp; Book</a>
      <a class="nav-link" data-page="dashboard">My Appointments</a>
    </div>
    <div class="nav-right">
      <button class="icon-btn" title="Reminders">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M18 8a6 6 0 1 0-12 0c0 7-3 9-3 9h18s-3-2-3-9"/><path d="M13.73 21a2 2 0 0 1-3.46 0"/></svg>
        <span class="dot-badge"></span>
      </button>
      <button class="avatar" onclick="showPage('dashboard')">SR</button>
    </div>
  </div>
</nav>

<!-- ===================== HOME PAGE ===================== -->
<main class="page is-active" data-page="home">

  <section class="hero">
    <div class="container hero-grid">
      <div>
        <span class="eyebrow">Online appointments, made simple</span>
        <h1>Book a doctor you<br>trust in <em>under a minute</em>.</h1>
        <p class="lead">Search, compare and confirm — all in one flow. No phone calls, no waiting on hold, no guessing if the slot is still free.</p>
        <div class="hero-ctas">
          <button class="btn btn-primary" onclick="showPage('book')">Book an appointment</button>
          <button class="btn btn-outline" onclick="toggleChat(true)">Talk to us</button>
        </div>
        <div class="trustline">
          <div><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4"><path d="M9 12l2 2 4-4"/><circle cx="12" cy="12" r="9"/></svg> Verified doctors</div>
          <div><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4"><rect x="4" y="11" width="16" height="9" rx="2"/><path d="M8 11V7a4 4 0 0 1 8 0v4"/></svg> Private &amp; secure</div>
          <div><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 3"/></svg> Instant confirmation</div>
        </div>
      </div>
      <div class="hero-art">
        <div class="blob"></div>
        <div class="float-card fc-confirm">
          <div class="fc-icon"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3"><path d="M9 12l2 2 4-4"/><circle cx="12" cy="12" r="9"/></svg></div>
          <div><div class="fc-title">Appointment confirmed</div><div class="fc-sub">Today · 5:00 PM</div></div>
        </div>
        <div class="float-card fc-doctor">
          <div class="fc-icon">DA</div>
          <div><div class="fc-title">Dr. Daniel Alvarez</div><div class="fc-sub">Dermatologist · Online</div></div>
        </div>
        <div class="float-card fc-rating">
          <div class="fc-icon">★</div>
          <div><div class="fc-title">4.9 rating</div><div class="fc-sub">312 reviews</div></div>
        </div>
      </div>
    </div>
  </section>

  <!-- SIGNATURE STEPPER PREVIEW STRIP (jumps into full flow) -->
  <div class="container stepper-wrap">
    <div class="stepper-card" style="padding:26px 30px;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:16px;">
      <div style="display:flex;gap:16px;align-items:center;">
        <div class="fc-icon" style="background:var(--teal-100);color:var(--teal-600);width:46px;height:46px;border-radius:14px;">
          <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2"><rect x="3" y="5" width="18" height="16" rx="2"/><path d="M3 10h18M8 3v4M16 3v4"/></svg>
        </div>
        <div>
          <h3 style="font-size:17px;">Ready when you are</h3>
          <p style="font-size:13.5px;">Pick a specialty, see real open slots, and leave with a confirmed time — start to finish, no back-and-forth.</p>
        </div>
      </div>
      <button class="btn btn-primary" onclick="showPage('book')">Start booking</button>
    </div>
  </div>

  <section class="trust-strip" style="margin-top:50px;">
    <div class="container trust-grid">
      <div class="trust-item"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 2l8 4v6c0 5-3.5 8-8 10-4.5-2-8-5-8-10V6l8-4z"/></svg> Licence-checked doctors</div>
      <div class="trust-item"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="4" y="11" width="16" height="9" rx="2"/><path d="M8 11V7a4 4 0 0 1 8 0v4"/></svg> Your records stay private</div>
      <div class="trust-item"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="9"/><path d="M12 7v5l3 3"/></svg> Slots update live</div>
      <div class="trust-item"><svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M3 7l5 5-5 5M14 7l5 5-5 5"/></svg> Free cancellation, 2h notice</div>
    </div>
  </section>

  <section class="section">
    <div class="container">
      <div class="section-head">
        <div>
          <span class="eyebrow">Top rated this week</span>
          <h2>Doctors people keep coming back to</h2>
        </div>
      </div>
      <div class="doc-scroll">

        <div class="doc-card">
          <div class="doc-top">
            <div class="doc-avatar" style="background:linear-gradient(135deg,#1bb6a4,#0f6b61);">MW</div>
            <div><div class="doc-name">Dr. Maria Wolf</div><div class="doc-rating">★ 4.9 · 214 reviews</div></div>
          </div>
          <div class="doc-tags"><span class="tag">Cardiologist</span><span class="tag loc">Sydney</span></div>
          <div class="doc-next">Next slot: <b>Today, 5:00 PM</b></div>
          <div class="doc-btns">
            <button class="btn btn-outline" onclick="openDrawer('Maria Wolf','MW','Cardiologist','Sydney','#1bb6a4,#0f6b61','$40','4.9')">Profile</button>
            <button class="btn btn-primary" onclick="bookDoctor('Maria Wolf','MW','Cardiologist','#1bb6a4,#0f6b61','$40')">Book now</button>
          </div>
        </div>

        <div class="doc-card">
          <div class="doc-top">
            <div class="doc-avatar" style="background:linear-gradient(135deg,#4f8ef7,#2f63c9);">DA</div>
            <div><div class="doc-name">Dr. Daniel Alvarez</div><div class="doc-rating">★ 4.8 · 189 reviews</div></div>
          </div>
          <div class="doc-tags"><span class="tag">Dermatologist</span><span class="tag loc">Melbourne</span></div>
          <div class="doc-next">Next slot: <b>Today, 6:30 PM</b></div>
          <div class="doc-btns">
            <button class="btn btn-outline" onclick="openDrawer('Daniel Alvarez','DA','Dermatologist','Melbourne','#4f8ef7,#2f63c9','$35','4.8')">Profile</button>
            <button class="btn btn-primary" onclick="bookDoctor('Daniel Alvarez','DA','Dermatologist','#4f8ef7,#2f63c9','$35')">Book now</button>
          </div>
        </div>

        <div class="doc-card">
          <div class="doc-top">
            <div class="doc-avatar" style="background:linear-gradient(135deg,#f0a93a,#c97f12);">SW</div>
            <div><div class="doc-name">Dr. Sina Winsman</div><div class="doc-rating">★ 4.9 · 301 reviews</div></div>
          </div>
          <div class="doc-tags"><span class="tag">Dentist</span><span class="tag loc">Sydney</span></div>
          <div class="doc-next">Next slot: <b>Tomorrow, 9:00 AM</b></div>
          <div class="doc-btns">
            <button class="btn btn-outline" onclick="openDrawer('Sina Winsman','SW','Dentist','Sydney','#f0a93a,#c97f12','$30','4.9')">Profile</button>
            <button class="btn btn-primary" onclick="bookDoctor('Sina Winsman','SW','Dentist','#f0a93a,#c97f12','$30')">Book now</button>
          </div>
        </div>

        <div class="doc-card">
          <div class="doc-top">
            <div class="doc-avatar" style="background:linear-gradient(135deg,#ef6a5d,#b8392e);">NW</div>
            <div><div class="doc-name">Dr. Nora Winderson</div><div class="doc-rating">★ 4.7 · 142 reviews</div></div>
          </div>
          <div class="doc-tags"><span class="tag">Cardiologist</span><span class="tag loc">Sydney</span></div>
          <div class="doc-next">Next slot: <b>Today, 3:00 PM</b></div>
          <div class="doc-btns">
            <button class="btn btn-outline" onclick="openDrawer('Nora Winderson','NW','Cardiologist','Sydney','#ef6a5d,#b8392e','$45','4.7')">Profile</button>
            <button class="btn btn-primary" onclick="bookDoctor('Nora Winderson','NW','Cardiologist','#ef6a5d,#b8392e','$45')">Book now</button>
          </div>
        </div>

      </div>
    </div>
  </section>

  <section class="section" style="padding-top:0;">
    <div class="container">
      <div class="section-head"><div><span class="eyebrow">From search to confirmed</span><h2>Three steps, no surprises</h2></div></div>
      <div class="how-grid">
        <div class="how-card"><div class="num">01</div><h4>Tell us what you need</h4><p>Specialty, city, and whether you'd rather see someone in person or on a video call.</p></div>
        <div class="how-card"><div class="num">02</div><h4>Pick a real open time</h4><p>The calendar only shows slots that are actually free right now — what you click is what you get.</p></div>
        <div class="how-card"><div class="num">03</div><h4>Get confirmed instantly</h4><p>A reminder lands by SMS and email, and it's saved to your account so you never lose track of it.</p></div>
      </div>
    </div>
  </section>

  <section class="section">
    <div class="container clinic-band">
      <span class="eyebrow" style="color:#9fdccb;">Partner network</span>
      <h2>Clinics and hospitals on the platform</h2>
      <p>Every listed clinic is verified before it can take bookings through Hello Doctor.</p>
      <div class="clinic-grid">
        <div class="clinic-tile"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 21V8l8-5 8 5v13"/><path d="M9 21v-6h6v6"/></svg><span>HAR Hospital</span></div>
        <div class="clinic-tile"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 2l9 6v14H3V8z"/></svg><span>I Clinic</span></div>
        <div class="clinic-tile"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="9"/><path d="M12 8v8M8 12h8"/></svg><span>Medical Center</span></div>
        <div class="clinic-tile"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 21V8l8-5 8 5v13"/><path d="M12 11v6M9 14h6"/></svg><span>City Hospital</span></div>
        <div class="clinic-tile"><svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 21s-7-4.5-7-10a4 4 0 0 1 7-2.6A4 4 0 0 1 19 11c0 5.5-7 10-7 10z"/></svg><span>Dental Clinic</span></div>
      </div>
    </div>
  </section>

</main>

<!-- ===================== BOOK PAGE (signature stepper) ===================== -->
<main class="page" data-page="book">
  <section class="section" style="padding-top:40px;">
    <div class="container" style="max-width:760px;">
      <div class="section-head" style="margin-bottom:18px;">
        <div><span class="eyebrow">Book an appointment</span><h2>Let's find your slot</h2></div>
      </div>

      <div class="stepper-card">
        <div class="stepper-head">
          <div class="stepper-titles">
            <div class="stp now" id="tab1"><span class="num">1</span>Specialty</div>
            <div class="stp" id="tab2"><span class="num">2</span>Doctor</div>
            <div class="stp" id="tab3"><span class="num">3</span>Date &amp; time</div>
            <div class="stp" id="tab4"><span class="num">4</span>Confirm</div>
          </div>
        </div>
        <div class="progress-track"><div class="progress-fill" id="progressFill"></div></div>

        <div class="step-body">

          <!-- STEP 1 -->
          <div class="step-panel active" id="panel1">
            <div class="field-grid">
              <div class="field">
                <label>Specialty</label>
                <select id="specialtySelect">
                  <option>Cardiologist</option><option>Dermatologist</option><option>Dentist</option><option>Pediatrician</option><option>General Practitioner</option>
                </select>
              </div>
              <div class="field">
                <label>Location</label>
                <select><option>Melbourne</option><option>Sydney</option><option>Brisbane</option></select>
              </div>
              <div class="field">
                <label>Visit type</label>
                <div class="visit-toggle">
                  <button class="sel" id="visitInPerson" onclick="setVisitType('inperson')">In person</button>
                  <button id="visitOnline" onclick="setVisitType('online')">Video call</button>
                </div>
              </div>
            </div>
            <div class="step-actions"><span></span><button class="btn btn-primary" onclick="goStep(2)">See doctors</button></div>
          </div>

          <!-- STEP 2 -->
          <div class="step-panel" id="panel2">
            <p style="margin-bottom:14px;font-size:13.5px;">3 doctors match your filters — pick one to see their open times.</p>
            <div class="pick-list">
              <div class="pick-row" onclick="pickDoctorRow(this,'Maria Wolf','MW','Cardiologist','#1bb6a4,#0f6b61','$40')">
                <div class="doc-avatar" style="width:46px;height:46px;font-size:14px;background:linear-gradient(135deg,#1bb6a4,#0f6b61);">MW</div>
                <div class="meta"><div class="name">Dr. Maria Wolf</div><div class="sub">Cardiologist · ★4.9 · $40 / visit</div></div>
                <span class="slot-chip">Today 5:00 PM</span>
              </div>
              <div class="pick-row" onclick="pickDoctorRow(this,'Nora Winderson','NW','Cardiologist','#ef6a5d,#b8392e','$45')">
                <div class="doc-avatar" style="width:46px;height:46px;font-size:14px;background:linear-gradient(135deg,#ef6a5d,#b8392e);">NW</div>
                <div class="meta"><div class="name">Dr. Nora Winderson</div><div class="sub">Cardiologist · ★4.7 · $45 / visit</div></div>
                <span class="slot-chip">Today 3:00 PM</span>
              </div>
              <div class="pick-row" onclick="pickDoctorRow(this,'Amir Hosseini','AH','Cardiologist','#129e8e,#063e3a','$38')">
                <div class="doc-avatar" style="width:46px;height:46px;font-size:14px;background:linear-gradient(135deg,#129e8e,#063e3a);">AH</div>
                <div class="meta"><div class="name">Dr. Amir Hosseini</div><div class="sub">Cardiologist · ★4.9 · $38 / visit</div></div>
                <span class="slot-chip">Tomorrow 10:30 AM</span>
              </div>
            </div>
            <div class="step-actions"><button class="btn btn-ghost" onclick="goStep(1)">Back</button><button class="btn btn-primary" id="toStep3Btn" disabled onclick="goStep(3)">Choose a time</button></div>
          </div>

          <!-- STEP 3 -->
          <div class="step-panel" id="panel3">
            <p style="margin-bottom:14px;font-size:13.5px;">Booking with <b id="chosenDocLabel">—</b>. Pick a day, then a time.</p>
            <div class="day-strip" id="dayStrip"></div>
            <div class="slot-grid" id="timeSlots"></div>
            <div class="step-actions"><button class="btn btn-ghost" onclick="goStep(2)">Back</button><button class="btn btn-primary" id="toStep4Btn" disabled onclick="goStep(4)">Continue</button></div>
          </div>

          <!-- STEP 4 -->
          <div class="step-panel" id="panel4">
            <div id="confirmForm">
              <div class="summary-card">
                <div class="summary-row"><span>Doctor</span><span id="sumDoctor">—</span></div>
                <div class="summary-row"><span>When</span><span id="sumTime">—</span></div>
                <div class="summary-row"><span>Visit type</span><span id="sumType">—</span></div>
                <div class="summary-row"><span>Total</span><span id="sumPrice">—</span></div>
              </div>
              <div class="field-grid" style="grid-template-columns:1fr 1fr;">
                <div class="field"><label>Full name</label><input id="patName" placeholder="e.g. Sara Reyes"></div>
                <div class="field"><label>Mobile number</label><input id="patPhone" placeholder="+61 4xx xxx xxx"></div>
              </div>
              <div class="step-actions"><button class="btn btn-ghost" onclick="goStep(3)">Back</button><button class="btn btn-primary" onclick="confirmBooking()">Confirm appointment</button></div>
            </div>

            <div id="successPanel" style="display:none;" class="success-box">
              <div class="ic"><svg width="28" height="28" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4"><path d="M9 12l2 2 4-4"/><circle cx="12" cy="12" r="9"/></svg></div>
              <h3 style="font-size:21px;">You're all set</h3>
              <p style="margin-top:8px;">A confirmation and reminder will be sent by SMS and email before your visit.</p>
              <div class="success-actions">
                <button class="btn btn-outline btn-sm">Add to calendar</button>
                <button class="btn btn-ghost btn-sm" onclick="showPage('dashboard')">View in My Appointments</button>
              </div>
            </div>
          </div>

        </div>
      </div>
    </div>
  </section>
</main>

<!-- ===================== DASHBOARD PAGE ===================== -->
<main class="page" data-page="dashboard">
  <section class="section">
    <div class="container">
      <div class="welcome-banner">
        <div><h2>Welcome back, Sara</h2><p>Your next visit is in 2 days.</p></div>
        <button class="btn btn-primary" style="background:#fff;color:var(--teal-700);" onclick="showPage('book')">Book another visit</button>
      </div>

      <div class="dash-grid">
        <div>
          <div class="dash-card">
            <h3>Upcoming appointment</h3>
            <div id="upcomingList">
              <div class="upcoming-card">
                <div class="upcoming-top">
                  <div class="doc-avatar" style="background:linear-gradient(135deg,#4f8ef7,#2f63c9);">DA</div>
                  <div><div class="doc-name">Dr. Daniel Alvarez · Dermatologist</div><div class="doc-rating" style="color:var(--ink-500);font-weight:600;">Sat, June 20 · 6:30 PM · Video call</div></div>
                </div>
                <div class="upcoming-actions">
                  <button class="btn btn-primary btn-sm">Join video call</button>
                  <button class="btn btn-outline btn-sm">Reschedule</button>
                  <button class="btn btn-danger-outline btn-sm" onclick="cancelUpcoming(this)">Cancel</button>
                </div>
              </div>
            </div>
          </div>

          <div class="dash-card">
            <h3>Past visits</h3>
            <div class="past-row">
              <div class="doc-avatar" style="width:46px;height:46px;font-size:14px;background:linear-gradient(135deg,#1bb6a4,#0f6b61);">MW</div>
              <div class="meta"><div class="doc-name" style="font-size:14px;">Dr. Maria Wolf</div><div class="doc-rating" style="color:var(--ink-500);font-weight:600;">May 28 · Cardiologist</div></div>
              <div class="acts">
                <button class="btn btn-ghost btn-sm">Download summary</button>
                <button class="btn btn-outline btn-sm" onclick="bookDoctor('Maria Wolf','MW','Cardiologist','#1bb6a4,#0f6b61','$40')">Book again</button>
                <button class="btn btn-primary btn-sm" onclick="toggleReview('rev1')">Leave a review</button>
              </div>
              <div class="review-inline" id="rev1">
                <div class="star-pick" id="stars1"></div>
                <textarea placeholder="How did the visit go?"></textarea>
                <button class="btn btn-primary btn-sm" style="margin-top:10px;" onclick="submitReview('rev1')">Submit review</button>
                <span id="thanks1" style="display:none;font-size:13px;color:var(--teal-700);font-weight:700;margin-left:10px;">Thanks for your feedback!</span>
              </div>
            </div>
            <div class="past-row">
              <div class="doc-avatar" style="width:46px;height:46px;font-size:14px;background:linear-gradient(135deg,#f0a93a,#c97f12);">SW</div>
              <div class="meta"><div class="doc-name" style="font-size:14px;">Dr. Sina Winsman</div><div class="doc-rating" style="color:var(--ink-500);font-weight:600;">Apr 12 · Dentist</div></div>
              <div class="acts">
                <button class="btn btn-ghost btn-sm">Download summary</button>
                <button class="btn btn-outline btn-sm" onclick="bookDoctor('Sina Winsman','SW','Dentist','#f0a93a,#c97f12','$30')">Book again</button>
                <button class="btn btn-primary btn-sm" onclick="toggleReview('rev2')">Leave a review</button>
              </div>
              <div class="review-inline" id="rev2">
                <div class="star-pick" id="stars2"></div>
                <textarea placeholder="How did the visit go?"></textarea>
                <button class="btn btn-primary btn-sm" style="margin-top:10px;" onclick="submitReview('rev2')">Submit review</button>
                <span id="thanks2" style="display:none;font-size:13px;color:var(--teal-700);font-weight:700;margin-left:10px;">Thanks for your feedback!</span>
              </div>
            </div>
          </div>
        </div>

        <div>
          <div class="dash-card">
            <h3>Reminder preferences</h3>
            <div class="toggle-row">SMS reminders <label class="switch"><input type="checkbox" checked><span class="slider-pill"></span></label></div>
            <div class="toggle-row">Email reminders <label class="switch"><input type="checkbox" checked><span class="slider-pill"></span></label></div>
            <div class="toggle-row">Push notifications <label class="switch"><input type="checkbox"><span class="slider-pill"></span></label></div>
          </div>
          <div class="dash-card">
            <h3>Health profile</h3>
            <div class="health-grid">
              <div><div class="l">BLOOD TYPE</div><div class="v">O+</div></div>
              <div><div class="l">ALLERGIES</div><div class="v">Penicillin</div></div>
              <div><div class="l">LAST CHECK-UP</div><div class="v">May 28</div></div>
              <div><div class="l">PREFERRED CLINIC</div><div class="v">I Clinic</div></div>
            </div>
            <button class="btn btn-ghost btn-sm" style="margin-top:14px;width:100%;">Edit health profile</button>
          </div>
        </div>
      </div>
    </div>
  </section>
</main>

<!-- ===================== DOCTOR PROFILE DRAWER ===================== -->
<div class="overlay" id="overlay" onclick="closeDrawer()"></div>
<div class="drawer" id="drawer">
  <div class="drawer-head">
    <div></div>
    <button class="drawer-close" onclick="closeDrawer()">✕</button>
  </div>
  <div class="drawer-body">
    <div class="drawer-avatar" id="drawerAvatar">MW</div>
    <h3 id="drawerName" style="font-size:22px;">Dr. Maria Wolf</h3>
    <p id="drawerSpec" style="margin-top:4px;">Cardiologist · Sydney</p>

    <div class="drawer-tabs">
      <div class="dtab active" onclick="dtab(this,'about')">About</div>
      <div class="dtab" onclick="dtab(this,'reviews')">Reviews</div>
      <div class="dtab" onclick="dtab(this,'avail')">Availability</div>
    </div>

    <div class="dtab-panel active" data-tab="about">
      <p>Board-certified specialist with over 12 years of experience, focused on preventive heart health and long-term care plans. Speaks English and Spanish.</p>
      <div class="fee-row"><span style="font-weight:700;font-size:13.5px;">Consultation fee</span><span class="amt" id="drawerFee">$40</span></div>
      <p style="font-size:12.5px;">Offers both in-person visits and video consultations.</p>
    </div>

    <div class="dtab-panel" data-tab="reviews">
      <div class="review-row"><div class="review-top"><span>Liam K.</span><span>2 weeks ago</span></div><div class="review-stars">★★★★★</div><div class="review-text">Explained everything clearly and didn't rush the appointment.</div></div>
      <div class="review-row"><div class="review-top"><span>Priya N.</span><span>1 month ago</span></div><div class="review-stars">★★★★★</div><div class="review-text">Easy to book and the video call quality was great.</div></div>
      <div class="review-row"><div class="review-top"><span>Tom B.</span><span>2 months ago</span></div><div class="review-stars">★★★★☆</div><div class="review-text">Good visit overall, slight delay getting started.</div></div>
    </div>

    <div class="dtab-panel" data-tab="avail">
      <p style="margin-bottom:10px;">Open slots are confirmed on the next step — no need to call ahead.</p>
      <div class="tag" style="margin-bottom:8px;display:inline-block;">Today 5:00 PM</div>
      <div class="tag" style="margin-bottom:8px;display:inline-block;">Today 6:00 PM</div>
      <div class="tag" style="margin-bottom:8px;display:inline-block;">Tomorrow 9:30 AM</div>
    </div>

    <button class="btn btn-primary" style="width:100%;margin-top:18px;" id="drawerBookBtn">Book this doctor</button>
  </div>
</div>

<!-- ===================== CHAT WIDGET ===================== -->
<button class="chat-fab" onclick="toggleChat()">
  <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 11.5a8.4 8.4 0 0 1-1.1 4.2L21 21l-5.3-1.1A8.5 8.5 0 1 1 21 11.5z"/></svg>
</button>
<div class="chat-panel" id="chatPanel">
  <div class="chat-head"><div class="t">Hello Doctor support</div><div class="s">Usually replies in a few minutes</div></div>
  <div class="chat-log" id="chatLog"><div class="bubble bot">Hi! How can I help with your appointment today?</div></div>
  <div class="quick-replies">
    <button class="qr-btn" onclick="quickReply('How do I cancel an appointment?','You can cancel from My Appointments up to 2 hours before your visit, free of charge.')">How do I cancel an appointment?</button>
    <button class="qr-btn" onclick="quickReply('Is my health data private?','Yes — your records are encrypted and only shared with the doctor you book.')">Is my health data private?</button>
    <button class="qr-btn" onclick="quickReply('Can I talk to a person?','Of course — connecting you with a support agent now.')">Talk to a real person</button>
  </div>
</div>

<!-- ===================== FOOTER ===================== -->
<footer>
  <div class="container foot-grid">
    <div>
      <div class="logo">Hello <span style="color:#52d9c6;">doctor</span></div>
      <p style="margin-top:14px;max-width:240px;">Booking a doctor shouldn't be harder than seeing one.</p>
    </div>
    <div>
      <h4>Company</h4>
      <a href="#">Services</a><a href="#">Our doctors</a><a href="#">Careers</a>
    </div>
    <div>
      <h4>Account</h4>
      <a href="#" onclick="showPage('dashboard')">My appointments</a><a href="#">Health profile</a><a href="#">Reminder settings</a>
    </div>
    <div>
      <h4>Stay in touch</h4>
      <p>Get health tips and slot openings from your favourite doctors.</p>
      <div style="display:flex;gap:8px;margin-top:10px;">
        <input placeholder="you@email.com" style="flex:1;padding:11px 12px;border-radius:8px;border:none;font-size:13px;">
        <button class="btn btn-primary btn-sm">Join</button>
      </div>
    </div>
  </div>
  <div class="container foot-bottom">
    <span>© 2026 Hello Doctor. All rights reserved.</span>
    <span>Terms &amp; Conditions · Privacy Policy</span>
  </div>
</footer>

<script>
  // ---------- page switching ----------
  function showPage(name){
    document.querySelectorAll('.page').forEach(p=>p.classList.toggle('is-active', p.dataset.page===name));
    document.querySelectorAll('.nav-link').forEach(l=>l.classList.toggle('active', l.dataset.page===name));
    window.scrollTo({top:0,behavior:'smooth'});
  }
  document.querySelectorAll('.nav-link').forEach(l=>l.addEventListener('click',()=>showPage(l.dataset.page)));
  document.querySelector('.nav-link[data-page="home"]').classList.add('active');

  // ---------- booking state ----------
  let booking = {doctor:null,initials:null,specialty:null,gradient:null,price:null,day:null,time:null,visitType:'In person'};

  function setVisitType(type){
    booking.visitType = type==='online' ? 'Video call' : 'In person';
    document.getElementById('visitInPerson').classList.toggle('sel', type==='inperson');
    document.getElementById('visitOnline').classList.toggle('sel', type==='online');
  }

  function goStep(n){
    for(let i=1;i<=4;i++){
      document.getElementById('panel'+i).classList.toggle('active', i===n);
      const tab=document.getElementById('tab'+i);
      tab.classList.toggle('now', i===n);
      tab.classList.toggle('done', i<n);
    }
    document.getElementById('progressFill').style.width=(n*25)+'%';
    if(n===3){ buildCalendar(); document.getElementById('chosenDocLabel').textContent = booking.doctor ? 'Dr. '+booking.doctor : '—'; }
    if(n===4){ fillSummary(); }
  }

  function pickDoctorRow(el,name,initials,specialty,gradient,price){
    document.querySelectorAll('.pick-row').forEach(r=>r.classList.remove('sel'));
    el.classList.add('sel');
    booking.doctor=name; booking.initials=initials; booking.specialty=specialty; booking.gradient=gradient; booking.price=price;
    document.getElementById('toStep3Btn').disabled=false;
  }

  function bookDoctor(name,initials,specialty,gradient,price){
    booking.doctor=name; booking.initials=initials; booking.specialty=specialty; booking.gradient=gradient; booking.price=price;
    closeDrawer();
    showPage('book');
    goStep(3);
  }

  // ---------- calendar ----------
  function buildCalendar(){
    const strip=document.getElementById('dayStrip');
    strip.innerHTML='';
    const dow=['Sun','Mon','Tue','Wed','Thu','Fri','Sat'];
    const today=new Date();
    for(let i=0;i<7;i++){
      const d=new Date(today); d.setDate(today.getDate()+i);
      const chip=document.createElement('div');
      chip.className='day-chip'+(i===0?' sel':'');
      chip.innerHTML='<div class="dow">'+(i===0?'Today':dow[d.getDay()])+'</div><div class="dnum">'+d.getDate()+'</div>';
      chip.onclick=()=>{ document.querySelectorAll('.day-chip').forEach(c=>c.classList.remove('sel')); chip.classList.add('sel'); booking.day = i===0?'Today':dow[d.getDay()]+' '+d.getDate(); buildSlots(i); };
      strip.appendChild(chip);
    }
    booking.day='Today';
    buildSlots(0);
  }

  function buildSlots(dayIndex){
    const all=['9:00 AM','9:30 AM','10:30 AM','11:00 AM','1:00 PM','2:30 PM','4:00 PM','5:00 PM','6:00 PM','6:30 PM'];
    const grid=document.getElementById('timeSlots');
    grid.innerHTML='';
    booking.time=null;
    document.getElementById('toStep4Btn').disabled=true;
    all.forEach((t,idx)=>{
      const taken = (dayIndex+idx)%4===0;
      const btn=document.createElement('button');
      btn.className='slot-btn';
      btn.textContent=t;
      if(taken){ btn.disabled=true; }
      else{
        btn.onclick=()=>{
          document.querySelectorAll('.slot-btn').forEach(b=>b.classList.remove('sel'));
          btn.classList.add('sel');
          booking.time=t;
          document.getElementById('toStep4Btn').disabled=false;
        };
      }
      grid.appendChild(btn);
    });
  }

  function fillSummary(){
    document.getElementById('sumDoctor').textContent = booking.doctor ? 'Dr. '+booking.doctor+' · '+booking.specialty : '—';
    document.getElementById('sumTime').textContent = (booking.day||'—')+', '+(booking.time||'—');
    document.getElementById('sumType').textContent = booking.visitType;
    document.getElementById('sumPrice').textContent = booking.price || '—';
  }

  function confirmBooking(){
    const name=document.getElementById('patName').value.trim();
    const phone=document.getElementById('patPhone').value.trim();
    if(!name||!phone){ alert('Please add your name and mobile number so the doctor can reach you.'); return; }
    document.getElementById('confirmForm').style.display='none';
    document.getElementById('successPanel').style.display='block';

    // reflect into dashboard
    const list=document.getElementById('upcomingList');
    const card=document.createElement('div');
    card.className='upcoming-card';
    card.style.marginTop='14px';
    card.innerHTML='<div class="upcoming-top"><div class="doc-avatar" style="background:linear-gradient(135deg,'+booking.gradient+');">'+booking.initials+'</div>'+
      '<div><div class="doc-name">Dr. '+booking.doctor+' · '+booking.specialty+'</div><div class="doc-rating" style="color:var(--ink-500);font-weight:600;">'+booking.day+' · '+booking.time+' · '+booking.visitType+'</div></div></div>'+
      '<div class="upcoming-actions"><button class="btn btn-primary btn-sm">Join / Get directions</button><button class="btn btn-outline btn-sm">Reschedule</button><button class="btn btn-danger-outline btn-sm" onclick="cancelUpcoming(this)">Cancel</button></div>';
    list.prepend(card);
  }

  function cancelUpcoming(btn){
    if(confirm('Cancel this appointment?')){
      btn.closest('.upcoming-card').remove();
    }
  }

  // ---------- doctor drawer ----------
  function openDrawer(name,initials,specialty,location,gradient,fee,rating){
    document.getElementById('drawerAvatar').style.background='linear-gradient(135deg,'+gradient+')';
    document.getElementById('drawerAvatar').textContent=initials;
    document.getElementById('drawerName').textContent='Dr. '+name;
    document.getElementById('drawerSpec').textContent=specialty+' · '+location+' · ★'+rating;
    document.getElementById('drawerFee').textContent=fee;
    document.getElementById('drawerBookBtn').onclick=()=>bookDoctor(name,initials,specialty,gradient,fee);
    document.getElementById('drawer').classList.add('open');
    document.getElementById('overlay').classList.add('open');
  }
  function closeDrawer(){
    document.getElementById('drawer').classList.remove('open');
    document.getElementById('overlay').classList.remove('open');
  }
  function dtab(el,tab){
    el.parentElement.querySelectorAll('.dtab').forEach(t=>t.classList.remove('active'));
    el.classList.add('active');
    el.closest('.drawer-body').querySelectorAll('.dtab-panel').forEach(p=>p.classList.toggle('active', p.dataset.tab===tab));
  }

  // ---------- reviews ----------
  function buildStars(id){
    const wrap=document.getElementById(id);
    wrap.innerHTML='';
    for(let i=1;i<=5;i++){
      const b=document.createElement('button');
      b.textContent='★';
      b.onclick=()=>{ wrap.querySelectorAll('button').forEach((x,idx)=>x.classList.toggle('on', idx<i)); };
      wrap.appendChild(b);
    }
  }
  buildStars('stars1'); buildStars('stars2');
  function toggleReview(id){ document.getElementById(id).classList.toggle('open'); }
  function submitReview(id){
    document.getElementById(id).querySelectorAll('button,textarea').forEach(el=>el.disabled=true);
    document.getElementById('thanks'+id.slice(-1)).style.display='inline';
  }

  // ---------- chat ----------
  function toggleChat(forceOpen){
    const panel=document.getElementById('chatPanel');
    if(forceOpen===true){ panel.classList.add('open'); return; }
    panel.classList.toggle('open');
  }
  function quickReply(question,answer){
    const log=document.getElementById('chatLog');
    log.innerHTML += '<div class="bubble user">'+question+'</div><div class="bubble bot">'+answer+'</div>';
    log.scrollTop=log.scrollHeight;
  }
</script>
</body>
</html>
