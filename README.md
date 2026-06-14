[AquaGalon-BiharIsyqi.html](https://github.com/user-attachments/files/28936637/AquaGalon-BiharIsyqi.html)
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0">
<title>AquaGalon Salatiga — Pesan Air Galon Online</title>
<meta name="description" content="Platform pesan antar air galon terpercaya di Salatiga. AQUA, Le Minerale, Club, dan lainnya. Pengiriman 1-2 jam!">
<style>
:root {
  --blue-50:#E6F1FB;--blue-100:#B5D4F4;--blue-200:#85B7EB;--blue-400:#378ADD;
  --blue-600:#185FA5;--blue-700:#0C447C;--blue-800:#0a3a6b;--blue-900:#042C53;
  --teal-50:#E1F5EE;--teal-100:#9FE1CB;--teal-400:#1D9E75;--teal-600:#0F6E56;
  --amber-50:#FAEEDA;--amber-400:#BA7517;--amber-600:#854F0B;
  --red-50:#FCEBEB;--red-400:#E24B4A;--red-600:#A32D2D;
  --green-50:#EAF3DE;--green-400:#639922;--green-600:#3B6D11;
  --gray-50:#F8F9FA;--gray-100:#F1F3F5;--gray-200:#E9ECEF;--gray-300:#DEE2E6;
  --gray-400:#CED4DA;--gray-500:#ADB5BD;--gray-600:#6C757D;--gray-700:#495057;
  --gray-800:#343A40;--gray-900:#212529;
  --white:#FFFFFF;--shadow-sm:0 1px 3px rgba(0,0,0,0.08);
  --shadow-md:0 4px 12px rgba(0,0,0,0.1);--shadow-lg:0 8px 24px rgba(0,0,0,0.12);
  --radius-sm:6px;--radius-md:10px;--radius-lg:14px;--radius-xl:20px;
  --font:-apple-system,BlinkMacSystemFont,'Segoe UI',sans-serif;
}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
body{font-family:var(--font);background:#F0F4F8;color:var(--gray-900);min-height:100vh}
button{cursor:pointer;font-family:var(--font);border:none;outline:none}
input,select,textarea{font-family:var(--font);outline:none;border:none}

/* ===== LAYOUT ===== */
.app{max-width:430px;margin:0 auto;background:var(--white);min-height:100vh;position:relative;overflow:hidden}
.screen{display:none;flex-direction:column;min-height:100vh}
.screen.active{display:flex}

/* ===== STATUS BAR ===== */
.status-bar{background:var(--blue-700);padding:12px 18px 8px;display:flex;justify-content:space-between;align-items:center;flex-shrink:0}
.status-bar .time{color:#fff;font-size:12px;font-weight:600}
.status-icons{display:flex;gap:6px;align-items:center}
.status-icons svg{width:14px;height:14px;fill:#fff}

/* ===== TOP BAR ===== */
.topbar{background:var(--blue-700);padding:10px 16px 12px;display:flex;align-items:center;justify-content:space-between;flex-shrink:0}
.topbar-title{color:#fff;font-size:16px;font-weight:600;flex:1;text-align:center}
.topbar-btn{background:none;color:#fff;width:32px;height:32px;display:flex;align-items:center;justify-content:center;border-radius:50%}
.topbar-btn:active{background:rgba(255,255,255,0.15)}
.topbar-btn svg{width:22px;height:22px;stroke:#fff;fill:none;stroke-width:1.8}

/* ===== SCROLLABLE CONTENT ===== */
.scroll{flex:1;overflow-y:auto;-webkit-overflow-scrolling:touch}
.scroll::-webkit-scrollbar{display:none}

/* ===== BOTTOM NAV ===== */
.bottom-nav{background:var(--white);border-top:1px solid var(--gray-200);display:flex;padding:6px 0 8px;flex-shrink:0}
.nav-item{flex:1;display:flex;flex-direction:column;align-items:center;gap:3px;padding:6px 4px;cursor:pointer;position:relative}
.nav-item svg{width:24px;height:24px;stroke:var(--gray-500);fill:none;stroke-width:1.8;transition:stroke 0.15s}
.nav-item span{font-size:10px;color:var(--gray-500);transition:color 0.15s;font-weight:500}
.nav-item.active svg{stroke:var(--blue-700)}
.nav-item.active span{color:var(--blue-700)}
.nav-badge{position:absolute;top:4px;right:calc(50% - 18px);background:var(--red-400);color:#fff;font-size:9px;font-weight:700;min-width:16px;height:16px;border-radius:8px;display:flex;align-items:center;justify-content:center;padding:0 4px}

/* ===== BUTTONS ===== */
.btn-primary{background:var(--blue-700);color:#fff;border-radius:var(--radius-md);padding:13px 20px;font-size:15px;font-weight:600;width:100%;transition:background 0.15s,transform 0.1s}
.btn-primary:active{background:var(--blue-800);transform:scale(0.99)}
.btn-secondary{background:var(--blue-50);color:var(--blue-700);border-radius:var(--radius-md);padding:11px 20px;font-size:14px;font-weight:600;border:1.5px solid var(--blue-100)}
.btn-outline{background:transparent;color:var(--blue-700);border-radius:var(--radius-md);padding:11px 20px;font-size:14px;font-weight:600;border:1.5px solid var(--blue-200)}
.btn-danger{background:var(--red-50);color:var(--red-600);border-radius:var(--radius-md);padding:11px 20px;font-size:14px;font-weight:600;border:1.5px solid #F7C1C1}

/* ===== BADGES ===== */
.badge{display:inline-flex;align-items:center;gap:3px;font-size:10px;font-weight:700;padding:3px 8px;border-radius:20px}
.badge-teal{background:var(--teal-50);color:var(--teal-600)}
.badge-amber{background:var(--amber-50);color:var(--amber-600)}
.badge-blue{background:var(--blue-50);color:var(--blue-700)}
.badge-red{background:var(--red-50);color:var(--red-600)}
.badge-green{background:var(--green-50);color:var(--green-600)}

/* ===== FORMS ===== */
.field{margin-bottom:14px}
.field label{font-size:12px;color:var(--gray-600);font-weight:600;display:block;margin-bottom:5px;text-transform:uppercase;letter-spacing:0.3px}
.field-inner{display:flex;align-items:center;border:1.5px solid var(--gray-300);border-radius:var(--radius-md);background:var(--gray-50);transition:border-color 0.15s}
.field-inner:focus-within{border-color:var(--blue-400);background:var(--white)}
.field-inner svg{width:18px;height:18px;stroke:var(--gray-500);fill:none;stroke-width:1.8;margin-left:12px;flex-shrink:0}
.field-inner input,.field-inner select,.field-inner textarea{flex:1;padding:11px 12px;font-size:14px;color:var(--gray-900);background:transparent}
.field-inner input::placeholder{color:var(--gray-400)}
.field-select{border:1.5px solid var(--gray-300);border-radius:var(--radius-md);background:var(--gray-50);padding:11px 12px;font-size:14px;color:var(--gray-900);width:100%;appearance:none;-webkit-appearance:none;cursor:pointer}
.field-select:focus{border-color:var(--blue-400)}
.field-textarea{border:1.5px solid var(--gray-300);border-radius:var(--radius-md);background:var(--gray-50);padding:10px 12px;font-size:14px;color:var(--gray-900);width:100%;resize:none}
.field-textarea:focus{border-color:var(--blue-400)}

/* ===== CARDS ===== */
.card{background:var(--white);border-radius:var(--radius-lg);box-shadow:var(--shadow-sm);border:1px solid var(--gray-100)}

/* ===== CHIPS ===== */
.chips{display:flex;gap:8px;padding:12px 16px;overflow-x:auto;scrollbar-width:none}
.chips::-webkit-scrollbar{display:none}
.chip{flex-shrink:0;padding:7px 14px;border-radius:20px;font-size:13px;font-weight:500;cursor:pointer;border:1.5px solid var(--gray-300);background:var(--white);color:var(--gray-600);transition:all 0.15s}
.chip.on{background:var(--blue-700);color:#fff;border-color:var(--blue-700)}

/* ===== TOAST ===== */
#toast{position:fixed;bottom:90px;left:50%;transform:translateX(-50%) translateY(20px);background:var(--gray-900);color:#fff;padding:10px 20px;border-radius:24px;font-size:13px;font-weight:500;opacity:0;transition:all 0.3s;z-index:9999;white-space:nowrap;pointer-events:none;max-width:90%}
#toast.show{opacity:1;transform:translateX(-50%) translateY(0)}

/* ===== MODAL ===== */
.modal-bg{position:fixed;inset:0;background:rgba(0,0,0,0.5);z-index:1000;display:none;align-items:flex-end;justify-content:center}
.modal-bg.open{display:flex}
.modal-box{background:var(--white);border-radius:var(--radius-xl) var(--radius-xl) 0 0;width:100%;max-width:430px;max-height:90vh;overflow-y:auto;padding:20px}
.modal-handle{width:40px;height:4px;background:var(--gray-300);border-radius:2px;margin:0 auto 20px}

/* ===== DIVIDER ===== */
.divider{height:8px;background:var(--gray-100);margin:0}
.sec-title{font-size:16px;font-weight:700;color:var(--gray-900);padding:16px 16px 8px}
.sec-subtitle{font-size:13px;color:var(--gray-600);padding:0 16px 12px}

/* ===== PRODUCT GRID ===== */
.prod-grid{display:grid;grid-template-columns:repeat(2,1fr);gap:10px;padding:0 16px 16px}
.prod-card{background:var(--white);border-radius:var(--radius-lg);border:1px solid var(--gray-200);overflow:hidden;cursor:pointer;transition:transform 0.15s,box-shadow 0.15s}
.prod-card:active{transform:scale(0.97);box-shadow:var(--shadow-md)}
.prod-img{height:90px;background:var(--blue-50);display:flex;align-items:center;justify-content:center;font-size:42px;position:relative}
.prod-body{padding:10px}
.prod-name{font-size:13px;font-weight:700;color:var(--gray-900);margin-bottom:2px;line-height:1.3}
.prod-sub{font-size:11px;color:var(--gray-500);margin-bottom:6px}
.prod-footer{display:flex;align-items:center;justify-content:space-between}
.prod-price{font-size:14px;font-weight:700;color:var(--blue-700)}
.add-btn{width:28px;height:28px;border-radius:8px;background:var(--blue-700);color:#fff;display:flex;align-items:center;justify-content:center;font-size:20px;line-height:1;transition:background 0.15s}
.add-btn:active{background:var(--blue-800)}
.prod-stock{font-size:10px;color:var(--teal-600);font-weight:600;margin-bottom:4px}

/* ===== STAR RATING ===== */
.stars{color:#EF9F27;font-size:11px;letter-spacing:1px}

/* ===== ORDER LIST ===== */
.order-card{background:var(--white);border-radius:var(--radius-lg);border:1px solid var(--gray-200);margin:0 16px 12px;overflow:hidden;cursor:pointer;transition:box-shadow 0.15s}
.order-card:active{box-shadow:var(--shadow-md)}
.order-header{background:var(--blue-50);padding:10px 14px;display:flex;align-items:center;justify-content:space-between}
.order-id{font-size:11px;font-weight:700;color:var(--blue-700)}
.order-date{font-size:11px;color:var(--gray-500)}
.order-body{padding:12px 14px}
.order-item-row{display:flex;align-items:center;gap:10px;margin-bottom:8px}
.order-item-icon{width:40px;height:40px;border-radius:10px;background:var(--blue-50);display:flex;align-items:center;justify-content:center;font-size:22px;flex-shrink:0}
.order-item-info p{font-size:13px;font-weight:600;color:var(--gray-900)}
.order-item-info span{font-size:11px;color:var(--gray-500)}
.order-footer{padding:10px 14px;border-top:1px solid var(--gray-100);display:flex;align-items:center;justify-content:space-between}
.order-total{font-size:14px;font-weight:700;color:var(--blue-700)}

/* ===== PROFILE ===== */
.profile-hero{background:var(--blue-700);padding:28px 20px 32px;text-align:center;color:#fff;position:relative}
.avatar-ring{width:76px;height:76px;border-radius:50%;border:3px solid rgba(255,255,255,0.3);background:rgba(255,255,255,0.15);display:flex;align-items:center;justify-content:center;margin:0 auto 12px;font-size:32px;color:#fff;position:relative}
.avatar-edit{position:absolute;bottom:-2px;right:-2px;width:22px;height:22px;background:var(--blue-400);border-radius:50%;display:flex;align-items:center;justify-content:center}
.avatar-edit svg{width:12px;height:12px;stroke:#fff;fill:none;stroke-width:2}
.profile-name{font-size:18px;font-weight:700;margin-bottom:4px}
.profile-sub{font-size:13px;opacity:0.8}
.profile-stats{display:grid;grid-template-columns:repeat(3,1fr);gap:0;margin-top:16px;border-radius:var(--radius-lg);overflow:hidden;background:rgba(255,255,255,0.12)}
.stat-item{padding:12px 8px;text-align:center;border-right:1px solid rgba(255,255,255,0.15)}
.stat-item:last-child{border-right:none}
.stat-num{font-size:18px;font-weight:700;color:#fff}
.stat-label{font-size:10px;color:rgba(255,255,255,0.75);margin-top:2px}
.menu-section{padding:8px 0}
.menu-section-title{font-size:11px;font-weight:700;color:var(--gray-400);padding:8px 16px 4px;text-transform:uppercase;letter-spacing:0.5px}
.menu-row{display:flex;align-items:center;gap:14px;padding:14px 16px;cursor:pointer;transition:background 0.1s;border-bottom:1px solid var(--gray-100)}
.menu-row:active{background:var(--gray-50)}
.menu-icon{width:36px;height:36px;border-radius:10px;display:flex;align-items:center;justify-content:center}
.menu-icon svg{width:20px;height:20px;fill:none;stroke-width:1.8}
.menu-row p{flex:1;font-size:14px;font-weight:600;color:var(--gray-800)}
.menu-row span{font-size:12px;color:var(--gray-400)}
.menu-chev svg{width:16px;height:16px;stroke:var(--gray-400);fill:none;stroke-width:2}

/* ===== DETAIL ===== */
.detail-hero{background:var(--blue-700);padding:20px 16px;color:#fff}
.detail-hero h2{font-size:18px;font-weight:700;margin-bottom:6px}
.detail-meta{display:flex;gap:16px;margin-top:8px}
.detail-meta span{font-size:12px;opacity:0.85;display:flex;align-items:center;gap:5px}
.detail-meta svg{width:14px;height:14px;stroke:#fff;fill:none;stroke-width:1.8}
.detail-section{padding:16px}
.detail-row{display:flex;align-items:flex-start;gap:12px;padding:12px 0;border-bottom:1px solid var(--gray-100)}
.detail-row:last-child{border-bottom:none}
.detail-icon{width:36px;height:36px;border-radius:10px;background:var(--blue-50);display:flex;align-items:center;justify-content:center;flex-shrink:0}
.detail-icon svg{width:18px;height:18px;stroke:var(--blue-700);fill:none;stroke-width:1.8}
.detail-info label{font-size:11px;color:var(--gray-500);font-weight:600;display:block;margin-bottom:2px}
.detail-info p{font-size:14px;font-weight:600;color:var(--gray-900)}

/* ===== TRACKER ===== */
.tracker{padding:16px}
.track-step{display:flex;gap:12px;padding-bottom:20px;position:relative}
.track-step:last-child{padding-bottom:0}
.track-step:not(:last-child)::after{content:'';position:absolute;left:15px;top:32px;width:2px;bottom:0;background:var(--gray-200)}
.track-step.done::after{background:var(--teal-400)}
.track-dot{width:32px;height:32px;border-radius:50%;display:flex;align-items:center;justify-content:center;flex-shrink:0;border:2px solid var(--gray-300);background:var(--white)}
.track-step.done .track-dot{background:var(--teal-400);border-color:var(--teal-400)}
.track-step.active .track-dot{background:var(--blue-700);border-color:var(--blue-700)}
.track-dot svg{width:16px;height:16px;stroke:#fff;fill:none;stroke-width:2.5}
.track-content label{font-size:11px;font-weight:700;text-transform:uppercase;letter-spacing:0.3px}
.track-step.done .track-content label{color:var(--teal-600)}
.track-step.active .track-content label{color:var(--blue-700)}
.track-step:not(.done):not(.active) .track-content label{color:var(--gray-400)}
.track-content p{font-size:12px;color:var(--gray-500);margin-top:2px}

/* ===== SEARCH ===== */
.search-wrap{position:relative}
.search-wrap svg{position:absolute;left:12px;top:50%;transform:translateY(-50%);width:18px;height:18px;stroke:var(--gray-400);fill:none;stroke-width:1.8}
.search-wrap input{width:100%;padding:10px 12px 10px 38px;border-radius:var(--radius-md);border:1.5px solid rgba(255,255,255,0.3);background:rgba(255,255,255,0.15);color:#fff;font-size:14px;font-family:var(--font)}
.search-wrap input::placeholder{color:rgba(255,255,255,0.6)}
.search-wrap input:focus{background:rgba(255,255,255,0.25);border-color:rgba(255,255,255,0.5)}

/* ===== HERO ===== */
.hero-card{background:var(--blue-700);margin:12px 16px;border-radius:var(--radius-xl);padding:18px;color:#fff;position:relative;overflow:hidden}
.hero-card::before{content:'💧';position:absolute;right:-10px;bottom:-20px;font-size:90px;opacity:0.12}
.hero-card h2{font-size:18px;font-weight:700;margin-bottom:6px}
.hero-card p{font-size:13px;opacity:0.85;margin-bottom:14px}
.hero-btn{background:#fff;color:var(--blue-700);border-radius:20px;padding:8px 18px;font-size:13px;font-weight:700;display:inline-flex;align-items:center;gap:6px}
.hero-btn svg{width:14px;height:14px;stroke:var(--blue-700);fill:none;stroke-width:2.5}

/* ===== PROMO BANNER ===== */
.promo-wrap{padding:0 16px;display:flex;gap:10px;overflow-x:auto;scrollbar-width:none;margin-bottom:8px}
.promo-wrap::-webkit-scrollbar{display:none}
.promo-item{flex-shrink:0;background:linear-gradient(135deg,#185FA5,#0C447C);border-radius:var(--radius-lg);padding:14px;width:210px;color:#fff;position:relative;overflow:hidden}
.promo-item::after{content:'';position:absolute;right:-20px;top:-20px;width:80px;height:80px;border-radius:50%;background:rgba(255,255,255,0.1)}
.promo-item h4{font-size:13px;font-weight:700;margin-bottom:4px}
.promo-item p{font-size:11px;opacity:0.85}
.promo-tag{background:rgba(255,255,255,0.2);font-size:10px;font-weight:700;padding:3px 8px;border-radius:10px;display:inline-block;margin-top:8px}
.promo-item.amber{background:linear-gradient(135deg,#EF9F27,#854F0B)}
.promo-item.teal{background:linear-gradient(135deg,#1D9E75,#0F6E56)}

/* ===== INFO STRIP ===== */
.info-strip{display:flex;gap:0;padding:0 16px 16px}
.info-box{flex:1;background:var(--gray-50);border-radius:var(--radius-md);padding:12px 8px;text-align:center;margin:0 4px;border:1px solid var(--gray-200)}
.info-box svg{width:22px;height:22px;stroke:var(--blue-700);fill:none;stroke-width:1.8;margin-bottom:6px}
.info-box strong{font-size:12px;font-weight:700;color:var(--gray-900);display:block;margin-bottom:2px}
.info-box span{font-size:10px;color:var(--gray-500)}

/* ===== LOGIN ===== */
.login-bg{background:var(--white);flex:1;display:flex;flex-direction:column}
.login-top{background:var(--blue-700);padding:40px 24px 48px;text-align:center}
.login-logo{width:64px;height:64px;border-radius:20px;background:rgba(255,255,255,0.15);display:flex;align-items:center;justify-content:center;margin:0 auto 14px;font-size:32px}
.login-top h1{color:#fff;font-size:22px;font-weight:700;margin-bottom:4px}
.login-top p{color:rgba(255,255,255,0.75);font-size:13px}
.login-card{background:var(--white);border-radius:var(--radius-xl) var(--radius-xl) 0 0;margin-top:-24px;padding:28px 24px 32px;flex:1;box-shadow:0 -4px 20px rgba(0,0,0,0.08)}
.login-footer{text-align:center;margin-top:16px;font-size:13px;color:var(--gray-500)}
.login-footer a{color:var(--blue-700);font-weight:700;cursor:pointer}
.social-divider{display:flex;align-items:center;gap:12px;margin:16px 0}
.social-divider::before,.social-divider::after{content:'';flex:1;height:1px;background:var(--gray-200)}
.social-divider span{font-size:12px;color:var(--gray-400);white-space:nowrap}

/* ===== CART OVERLAY ===== */
.cart-item-row{display:flex;align-items:center;gap:12px;padding:12px 0;border-bottom:1px solid var(--gray-100)}
.cart-item-emoji{width:44px;height:44px;border-radius:10px;background:var(--blue-50);display:flex;align-items:center;justify-content:center;font-size:24px;flex-shrink:0}
.cart-item-info{flex:1}
.cart-item-info p{font-size:13px;font-weight:700;color:var(--gray-900);margin-bottom:2px}
.cart-item-info span{font-size:12px;color:var(--gray-500)}
.qty-ctrl{display:flex;align-items:center;gap:8px}
.qty-btn{width:28px;height:28px;border-radius:8px;background:var(--blue-50);color:var(--blue-700);font-size:18px;display:flex;align-items:center;justify-content:center;font-weight:700;line-height:1;cursor:pointer;border:none;font-family:var(--font)}
.qty-num{font-size:14px;font-weight:700;min-width:24px;text-align:center;color:var(--gray-900)}
.cart-price{font-size:13px;font-weight:700;color:var(--blue-700)}

/* ===== RATING ===== */
.review-card{background:var(--white);border-radius:var(--radius-lg);border:1px solid var(--gray-200);padding:14px;margin-bottom:10px}
.reviewer{display:flex;align-items:center;gap:10px;margin-bottom:8px}
.reviewer-avatar{width:36px;height:36px;border-radius:50%;background:var(--blue-100);display:flex;align-items:center;justify-content:center;font-size:14px;font-weight:700;color:var(--blue-700)}
.reviewer-name{font-size:13px;font-weight:700;color:var(--gray-900)}
.reviewer-date{font-size:11px;color:var(--gray-400)}
.review-text{font-size:13px;color:var(--gray-600);line-height:1.5}

/* ===== DRIVER CARD ===== */
.driver-card{background:var(--blue-700);border-radius:var(--radius-xl);padding:16px;color:#fff;margin:0 16px 16px;display:flex;align-items:center;gap:14px}
.driver-avatar{width:52px;height:52px;border-radius:50%;border:2px solid rgba(255,255,255,0.3);background:rgba(255,255,255,0.15);display:flex;align-items:center;justify-content:center;font-size:24px;flex-shrink:0}
.driver-info p{font-size:15px;font-weight:700}
.driver-info span{font-size:12px;opacity:0.8;display:block;margin-top:2px}
.driver-info small{font-size:11px;opacity:0.7}
.driver-actions{display:flex;gap:8px;margin-left:auto}
.driver-btn{width:40px;height:40px;border-radius:50%;background:rgba(255,255,255,0.15);display:flex;align-items:center;justify-content:center;cursor:pointer;border:none}
.driver-btn svg{width:20px;height:20px;stroke:#fff;fill:none;stroke-width:1.8}

/* ===== EMPTY STATE ===== */
.empty-state{text-align:center;padding:48px 24px}
.empty-icon{font-size:56px;margin-bottom:16px;opacity:0.4}
.empty-state h3{font-size:16px;font-weight:700;color:var(--gray-700);margin-bottom:6px}
.empty-state p{font-size:13px;color:var(--gray-400);line-height:1.5}

/* ===== SHIMMER ===== */
@keyframes shimmer{0%{background-position:-200% 0}100%{background-position:200% 0}}

/* ===== RESPONSIVE ===== */
@media(max-width:430px){.app{max-width:100vw}}
</style>
</head>
<body>
<div class="app" id="app">

<!-- ===== TOAST ===== -->
<div id="toast"></div>

<!-- ===== SCREEN: LOGIN ===== -->
<div class="screen active" id="screen-login">
  <div class="login-bg">
    <div class="login-top">
      <div class="login-logo">💧</div>
      <h1>AquaGalon Salatiga</h1>
      <p>Air bersih, langsung ke pintumu</p>
    </div>
    <div class="login-card">
      <div class="field">
        <label>Email atau No. HP</label>
        <div class="field-inner">
          <svg viewBox="0 0 24 24"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="M2 7l10 7 10-7"/></svg>
          <input type="text" placeholder="contoh@email.com" id="loginEmail" value="biharisyqi@gmail.com">
        </div>
      </div>
      <div class="field">
        <label>Kata Sandi</label>
        <div class="field-inner">
          <svg viewBox="0 0 24 24"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0110 0v4"/></svg>
          <input type="password" placeholder="••••••••" id="loginPass" value="password123">
          <div style="padding-right:12px;cursor:pointer" onclick="togglePass()">
            <svg viewBox="0 0 24 24" style="width:18px;height:18px;stroke:var(--gray-400);fill:none;stroke-width:1.8"><path d="M1 12s4-8 11-8 11 8 11 8-4 8-11 8-11-8-11-8z"/><circle cx="12" cy="12" r="3"/></svg>
          </div>
        </div>
      </div>
      <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:20px">
        <label style="display:flex;align-items:center;gap:6px;font-size:13px;color:var(--gray-600);cursor:pointer">
          <input type="checkbox" checked style="width:14px;height:14px;accent-color:var(--blue-700)">
          Ingat saya
        </label>
        <span style="font-size:13px;color:var(--blue-700);font-weight:600;cursor:pointer">Lupa password?</span>
      </div>
      <button class="btn-primary" onclick="doLogin()">Masuk</button>
      <div class="social-divider"><span>atau masuk dengan</span></div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px">
        <button onclick="doLogin()" style="background:var(--white);border:1.5px solid var(--gray-300);border-radius:var(--radius-md);padding:11px;font-size:13px;font-weight:600;color:var(--gray-700);display:flex;align-items:center;justify-content:center;gap:8px;cursor:pointer">
          <span>🔴</span> Google
        </button>
        <button onclick="doLogin()" style="background:var(--white);border:1.5px solid var(--gray-300);border-radius:var(--radius-md);padding:11px;font-size:13px;font-weight:600;color:var(--gray-700);display:flex;align-items:center;justify-content:center;gap:8px;cursor:pointer">
          <span>📘</span> Facebook
        </button>
      </div>
      <div class="login-footer">Belum punya akun? <a onclick="showRegister()">Daftar gratis</a></div>
    </div>
  </div>
</div>

<!-- ===== SCREEN: REGISTER ===== -->
<div class="screen" id="screen-register">
  <div class="login-bg">
    <div class="login-top" style="padding:30px 24px 48px">
      <div class="login-logo">💧</div>
      <h1>Buat Akun Baru</h1>
      <p>Bergabung dengan 5.000+ pelanggan Salatiga</p>
    </div>
    <div class="login-card">
      <div class="field">
        <label>Nama Lengkap</label>
        <div class="field-inner">
          <svg viewBox="0 0 24 24"><path d="M20 21v-2a4 4 0 00-4-4H8a4 4 0 00-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
          <input type="text" placeholder="Bihar Isyqi">
        </div>
      </div>
      <div class="field">
        <label>No. HP (WhatsApp)</label>
        <div class="field-inner">
          <svg viewBox="0 0 24 24"><path d="M22 16.92v3a2 2 0 01-2.18 2A19.79 19.79 0 013.08 4.18 2 2 0 015.06 2h3a2 2 0 012 1.72c.127.96.361 1.903.7 2.81a2 2 0 01-.45 2.11L9.09 9.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0122 16.92z"/></svg>
          <input type="tel" placeholder="0812-xxxx-xxxx">
        </div>
      </div>
      <div class="field">
        <label>Email</label>
        <div class="field-inner">
          <svg viewBox="0 0 24 24"><rect x="2" y="4" width="20" height="16" rx="2"/><path d="M2 7l10 7 10-7"/></svg>
          <input type="email" placeholder="email@contoh.com">
        </div>
      </div>
      <div class="field">
        <label>Kata Sandi</label>
        <div class="field-inner">
          <svg viewBox="0 0 24 24"><rect x="3" y="11" width="18" height="11" rx="2"/><path d="M7 11V7a5 5 0 0110 0v4"/></svg>
          <input type="password" placeholder="Minimal 8 karakter">
        </div>
      </div>
      <div class="field">
        <label>Alamat Lengkap di Salatiga</label>
        <div class="field-inner">
          <svg viewBox="0 0 24 24" style="align-self:flex-start;margin-top:11px"><path d="M21 10c0 7-9 13-9 13S3 17 3 10a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg>
          <textarea class="field-textarea" rows="2" placeholder="Jl. Diponegoro No. 5, Sidorejo, Salatiga" style="border:none;background:transparent;padding:11px 12px 11px 12px"></textarea>
        </div>
      </div>
      <button class="btn-primary" onclick="doLogin()">Daftar Sekarang</button>
      <div class="login-footer" style="margin-top:12px">Sudah punya akun? <a onclick="showLogin()">Masuk di sini</a></div>
    </div>
  </div>
</div>

<!-- ===== SCREEN: MAIN ===== -->
<div class="screen" id="screen-main">
  <!-- Status bar -->
  <div class="status-bar">
    <span class="time" id="clockTime">09:41</span>
    <div class="status-icons">
      <svg viewBox="0 0 24 24"><path d="M1.5 8.5S5 4 12 4s10.5 4.5 10.5 4.5M5 12s2.5-2.5 7-2.5S19 12 19 12M8.5 15.5S10 14 12 14s3.5 1.5 3.5 1.5M12 19h.01"/></svg>
      <svg viewBox="0 0 24 24"><path d="M22 17H2M22 11H6M22 5h-8"/></svg>
      <svg viewBox="0 0 24 24"><rect x="2" y="7" width="18" height="11" rx="2"/><path d="M22 11v3"/></svg>
    </div>
  </div>

  <!-- Tab contents -->
  <div class="scroll" id="tab-beranda">
    <!-- Hero greeting -->
    <div style="background:var(--blue-700);padding:14px 16px 18px;color:#fff">
      <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:14px">
        <div>
          <p style="font-size:12px;opacity:0.8;margin-bottom:2px">📍 Salatiga, Jawa Tengah</p>
          <h2 style="font-size:17px;font-weight:700">Halo, Bihar Isyqi! 👋</h2>
        </div>
        <div style="display:flex;gap:8px">
          <div style="position:relative;cursor:pointer" onclick="showCart()">
            <div style="width:38px;height:38px;border-radius:50%;background:rgba(255,255,255,0.15);display:flex;align-items:center;justify-content:center">
              <svg style="width:20px;height:20px;stroke:#fff;fill:none;stroke-width:1.8" viewBox="0 0 24 24"><path d="M6 2L3 6v14a2 2 0 002 2h14a2 2 0 002-2V6l-3-4z"/><path d="M3 6h18M16 10a4 4 0 01-8 0"/></svg>
            </div>
            <div class="nav-badge" id="cartBadge" style="display:none;top:0;right:-2px">0</div>
          </div>
          <div style="width:38px;height:38px;border-radius:50%;background:rgba(255,255,255,0.15);display:flex;align-items:center;justify-content:center;cursor:pointer" onclick="showNotif()">
            <svg style="width:20px;height:20px;stroke:#fff;fill:none;stroke-width:1.8" viewBox="0 0 24 24"><path d="M18 8A6 6 0 006 8c0 7-3 9-3 9h18s-3-2-3-9M13.73 21a2 2 0 01-3.46 0"/></svg>
          </div>
        </div>
      </div>
      <div class="search-wrap">
        <svg viewBox="0 0 24 24"><circle cx="11" cy="11" r="8"/><path d="M21 21l-4.35-4.35"/></svg>
        <input type="text" placeholder="Cari galon, merek, atau produk...">
      </div>
    </div>

    <!-- Chips filter -->
    <div class="chips" id="categoryChips">
      <div class="chip on" onclick="filterCat(this)">Semua</div>
      <div class="chip" onclick="filterCat(this)">Galon 19L</div>
      <div class="chip" onclick="filterCat(this)">Galon 15L</div>
      <div class="chip" onclick="filterCat(this)">Isi Ulang</div>
      <div class="chip" onclick="filterCat(this)">Dispenser</div>
      <div class="chip" onclick="filterCat(this)">Aksesoris</div>
    </div>

    <!-- Promo banners -->
    <div class="promo-wrap">
      <div class="promo-item">
        <h4>🎉 Gratis Ongkir!</h4>
        <p>Order pertamamu diantar gratis ke seluruh Salatiga</p>
        <div class="promo-tag">Pakai kode: AQUA1ST</div>
      </div>
      <div class="promo-item amber">
        <h4>⚡ Flash Sale!</h4>
        <p>AQUA 19L hanya Rp 17.000 hari ini saja</p>
        <div class="promo-tag">Hari ini saja</div>
      </div>
      <div class="promo-item teal">
        <h4>📦 Langganan Galon</h4>
        <p>Hemat 15% dengan berlangganan mingguan</p>
        <div class="promo-tag">Mulai Rp 68.000/bln</div>
      </div>
    </div>

    <!-- Info strip -->
    <div class="info-strip" style="padding:0 12px 12px">
      <div class="info-box">
        <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="M12 6v6l4 2"/></svg>
        <strong>1–2 Jam</strong>
        <span>Pengiriman cepat</span>
      </div>
      <div class="info-box">
        <svg viewBox="0 0 24 24"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>
        <strong>Resmi BPOM</strong>
        <span>Produk bersertifikat</span>
      </div>
      <div class="info-box">
        <svg viewBox="0 0 24 24"><rect x="2" y="5" width="20" height="14" rx="2"/><path d="M2 10h20"/></svg>
        <strong>COD + QRIS</strong>
        <span>Bayar fleksibel</span>
      </div>
    </div>

    <div class="divider"></div>

    <!-- Products: Terlaris -->
    <div class="sec-title">🔥 Terlaris di Salatiga</div>
    <div class="prod-grid" id="prodGrid"></div>

    <div class="divider"></div>

    <!-- Ulasan -->
    <div class="sec-title">⭐ Apa Kata Pelanggan</div>
    <div style="padding:0 16px 16px">
      <div class="review-card">
        <div class="reviewer">
          <div class="reviewer-avatar">BI</div>
          <div>
            <div class="reviewer-name">Bihar Isyqi</div>
            <div class="reviewer-date">12 Jun 2026</div>
          </div>
          <div class="stars" style="margin-left:auto">★★★★★</div>
        </div>
        <div class="review-text">Pengiriman super cepat, kurang dari 1 jam sudah sampai. Galon masih segel, puas banget! Sudah langganan 3 bulan.</div>
      </div>
      <div class="review-card">
        <div class="reviewer">
          <div class="reviewer-avatar" style="background:var(--teal-50);color:var(--teal-600)">CR</div>
          <div>
            <div class="reviewer-name">Cholid Rianto</div>
            <div class="reviewer-date">10 Jun 2026</div>
          </div>
          <div class="stars" style="margin-left:auto">★★★★★</div>
        </div>
        <div class="review-text">Harga lebih murah dari toko offline, dan bisa order lewat HP. Kurirnya juga ramah. Highly recommended!</div>
      </div>
    </div>

    <div style="height:80px"></div>
  </div>

  <!-- Tab: Semua Jadwal (Pesanan) -->
  <div class="scroll" id="tab-jadwal" style="display:none">
    <div style="background:var(--white);padding:16px;border-bottom:1px solid var(--gray-200)">
      <h2 style="font-size:18px;font-weight:700;color:var(--gray-900);margin-bottom:12px">Pesanan Saya</h2>
      <div class="chips" style="padding:0;gap:8px">
        <div class="chip on" style="font-size:12px" onclick="filterOrder(this,'Aktif')">Aktif</div>
        <div class="chip" style="font-size:12px" onclick="filterOrder(this,'Selesai')">Selesai</div>
        <div class="chip" style="font-size:12px" onclick="filterOrder(this,'Dibatalkan')">Dibatalkan</div>
      </div>
    </div>
    <div id="orderList" style="padding:16px 0"></div>
    <div style="height:80px"></div>
  </div>

  <!-- Tab: Tambah (Buat Pesanan) -->
  <div class="scroll" id="tab-tambah" style="display:none">
    <div style="background:var(--blue-700);padding:16px 16px 20px;color:#fff">
      <h2 style="font-size:18px;font-weight:700;margin-bottom:4px">Buat Pesanan Baru</h2>
      <p style="font-size:13px;opacity:0.8">Isi formulir di bawah ini</p>
    </div>
    <div style="padding:16px">
      <!-- Produk pilihan -->
      <div style="margin-bottom:16px">
        <div style="font-size:14px;font-weight:700;color:var(--gray-800);margin-bottom:10px;display:flex;align-items:center;gap:8px">
          <span style="width:24px;height:24px;background:var(--blue-700);border-radius:50%;display:flex;align-items:center;justify-content:center;color:#fff;font-size:12px;font-weight:700">1</span>
          Pilih Produk
        </div>
        <div id="orderProdList" style="display:flex;flex-direction:column;gap:8px"></div>
      </div>

      <div style="margin-bottom:16px">
        <div style="font-size:14px;font-weight:700;color:var(--gray-800);margin-bottom:10px;display:flex;align-items:center;gap:8px">
          <span style="width:24px;height:24px;background:var(--blue-700);border-radius:50%;display:flex;align-items:center;justify-content:center;color:#fff;font-size:12px;font-weight:700">2</span>
          Alamat Pengiriman
        </div>
        <div class="field">
          <label>Alamat Lengkap</label>
          <div class="field-inner">
            <svg viewBox="0 0 24 24" style="align-self:flex-start;margin-top:10px"><path d="M21 10c0 7-9 13-9 13S3 17 3 10a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg>
            <textarea class="field-textarea" rows="2" id="orderAlamat" placeholder="Jl. Diponegoro No. 5, Sidorejo, Salatiga" style="border:none;background:transparent;padding:10px 12px"></textarea>
          </div>
        </div>
        <div class="field" style="margin-bottom:0">
          <label>Kelurahan / Kecamatan</label>
          <select class="field-select" id="orderKec">
            <option>Sidorejo</option>
            <option>Sidomukti</option>
            <option>Tingkir</option>
            <option>Argomulyo</option>
          </select>
        </div>
      </div>

      <div style="margin-bottom:16px">
        <div style="font-size:14px;font-weight:700;color:var(--gray-800);margin-bottom:10px;display:flex;align-items:center;gap:8px">
          <span style="width:24px;height:24px;background:var(--blue-700);border-radius:50%;display:flex;align-items:center;justify-content:center;color:#fff;font-size:12px;font-weight:700">3</span>
          Waktu &amp; Pembayaran
        </div>
        <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px">
          <div class="field" style="margin-bottom:0">
            <label>Waktu Kirim</label>
            <select class="field-select" id="orderWaktu">
              <option>Sekarang</option>
              <option>30 menit lagi</option>
              <option>1 jam lagi</option>
              <option>2 jam lagi</option>
              <option>Jadwalkan</option>
            </select>
          </div>
          <div class="field" style="margin-bottom:0">
            <label>Pembayaran</label>
            <select class="field-select" id="orderBayar">
              <option>COD Tunai</option>
              <option>Transfer Bank</option>
              <option>QRIS</option>
              <option>GoPay</option>
              <option>OVO</option>
            </select>
          </div>
        </div>
      </div>

      <div class="field">
        <label>Catatan untuk Kurir (Opsional)</label>
        <div class="field-inner">
          <svg viewBox="0 0 24 24" style="align-self:flex-start;margin-top:10px"><path d="M14 2H6a2 2 0 00-2 2v16a2 2 0 002 2h12a2 2 0 002-2V8z"/><polyline points="14,2 14,8 20,8"/></svg>
          <textarea class="field-textarea" rows="2" id="orderCatatan" placeholder="Contoh: Taruh di depan pintu, ring bel 2x" style="border:none;background:transparent;padding:10px 12px"></textarea>
        </div>
      </div>

      <!-- Ringkasan -->
      <div style="background:var(--blue-50);border:1px solid var(--blue-100);border-radius:var(--radius-lg);padding:14px;margin-bottom:16px" id="orderSummary">
        <div style="font-size:13px;font-weight:700;color:var(--blue-700);margin-bottom:10px">📋 Ringkasan Pesanan</div>
        <div id="summaryItems"></div>
        <div style="border-top:1px solid var(--blue-100);margin-top:8px;padding-top:8px">
          <div style="display:flex;justify-content:space-between;font-size:13px;color:var(--gray-600);margin-bottom:4px">
            <span>Subtotal</span><span id="sumSubtotal">Rp 0</span>
          </div>
          <div style="display:flex;justify-content:space-between;font-size:13px;color:var(--teal-600);margin-bottom:4px">
            <span>Ongkos kirim</span><span>GRATIS 🎉</span>
          </div>
          <div style="display:flex;justify-content:space-between;font-size:15px;font-weight:700;color:var(--blue-700);margin-top:6px">
            <span>Total</span><span id="sumTotal">Rp 0</span>
          </div>
        </div>
      </div>

      <button class="btn-primary" onclick="submitOrder()" style="margin-bottom:8px">
        ✅ Konfirmasi Pesanan
      </button>
      <button class="btn-outline" onclick="showCart()" style="width:100%">
        🛒 Lihat Keranjang
      </button>
    </div>
    <div style="height:80px"></div>
  </div>

  <!-- Tab: Profil -->
  <div class="scroll" id="tab-profil" style="display:none">
    <div class="profile-hero">
      <div class="avatar-ring">
        👤
        <div class="avatar-edit">
          <svg viewBox="0 0 24 24"><path d="M11 4H4a2 2 0 00-2 2v14a2 2 0 002 2h14a2 2 0 002-2v-7"/><path d="M18.5 2.5a2.121 2.121 0 013 3L12 15l-4 1 1-4 9.5-9.5z"/></svg>
        </div>
      </div>
      <div class="profile-name">Bihar Isyqi</div>
      <div class="profile-sub">📍 Salatiga • Member sejak 2024</div>
      <div class="profile-stats">
        <div class="stat-item">
          <div class="stat-num">24</div>
          <div class="stat-label">Pesanan</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">Rp 480k</div>
          <div class="stat-label">Total Belanja</div>
        </div>
        <div class="stat-item">
          <div class="stat-num">4.9⭐</div>
          <div class="stat-label">Rating</div>
        </div>
      </div>
    </div>

    <div class="menu-section">
      <div class="menu-section-title">Akun Saya</div>
      <div class="menu-row" onclick="showToast('Fitur edit profil')">
        <div class="menu-icon" style="background:var(--blue-50)">
          <svg viewBox="0 0 24 24" style="stroke:var(--blue-700)"><path d="M20 21v-2a4 4 0 00-4-4H8a4 4 0 00-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
        </div>
        <p>Edit Profil</p>
        <div class="menu-chev"><svg viewBox="0 0 24 24"><polyline points="9,18 15,12 9,6"/></svg></div>
      </div>
      <div class="menu-row" onclick="showToast('Fitur alamat tersimpan')">
        <div class="menu-icon" style="background:var(--teal-50)">
          <svg viewBox="0 0 24 24" style="stroke:var(--teal-600)"><path d="M21 10c0 7-9 13-9 13S3 17 3 10a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg>
        </div>
        <p>Alamat Tersimpan</p>
        <div class="menu-chev"><svg viewBox="0 0 24 24"><polyline points="9,18 15,12 9,6"/></svg></div>
      </div>
      <div class="menu-row" onclick="showToast('Fitur riwayat pembayaran')">
        <div class="menu-icon" style="background:var(--amber-50)">
          <svg viewBox="0 0 24 24" style="stroke:var(--amber-600)"><rect x="2" y="5" width="20" height="14" rx="2"/><path d="M2 10h20"/></svg>
        </div>
        <p>Metode Pembayaran</p>
        <div class="menu-chev"><svg viewBox="0 0 24 24"><polyline points="9,18 15,12 9,6"/></svg></div>
      </div>
    </div>

    <div class="menu-section">
      <div class="menu-section-title">Layanan</div>
      <div class="menu-row" onclick="showToast('Fitur notifikasi')">
        <div class="menu-icon" style="background:#F3E8FF">
          <svg viewBox="0 0 24 24" style="stroke:#9333EA"><path d="M18 8A6 6 0 006 8c0 7-3 9-3 9h18s-3-2-3-9M13.73 21a2 2 0 01-3.46 0"/></svg>
        </div>
        <p>Notifikasi</p>
        <div style="display:flex;align-items:center;gap:8px">
          <span style="background:var(--red-400);color:#fff;font-size:10px;font-weight:700;padding:2px 7px;border-radius:10px">3</span>
          <div class="menu-chev"><svg viewBox="0 0 24 24"><polyline points="9,18 15,12 9,6"/></svg></div>
        </div>
      </div>
      <div class="menu-row" onclick="showLangganan()">
        <div class="menu-icon" style="background:var(--teal-50)">
          <svg viewBox="0 0 24 24" style="stroke:var(--teal-600)"><path d="M20.84 4.61a5.5 5.5 0 00-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 00-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 000-7.78z"/></svg>
        </div>
        <p>Langganan Galon</p>
        <div class="menu-chev"><svg viewBox="0 0 24 24"><polyline points="9,18 15,12 9,6"/></svg></div>
      </div>
      <div class="menu-row" onclick="showToast('Hubungi customer service')">
        <div class="menu-icon" style="background:var(--green-50)">
          <svg viewBox="0 0 24 24" style="stroke:var(--green-600)"><path d="M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2z"/></svg>
        </div>
        <p>Bantuan &amp; CS</p>
        <div class="menu-chev"><svg viewBox="0 0 24 24"><polyline points="9,18 15,12 9,6"/></svg></div>
      </div>
    </div>

    <div class="menu-section">
      <div class="menu-section-title">Aplikasi</div>
      <div class="menu-row" onclick="showToast('Versi 1.2.0 — terbaru')">
        <div class="menu-icon" style="background:var(--gray-100)">
          <svg viewBox="0 0 24 24" style="stroke:var(--gray-600)"><circle cx="12" cy="12" r="10"/><path d="M12 16v-4M12 8h.01"/></svg>
        </div>
        <p>Tentang Aplikasi</p>
        <span style="font-size:12px;color:var(--gray-400)">v1.2.0</span>
      </div>
      <div class="menu-row" onclick="doLogout()">
        <div class="menu-icon" style="background:var(--red-50)">
          <svg viewBox="0 0 24 24" style="stroke:var(--red-600)"><path d="M9 21H5a2 2 0 01-2-2V5a2 2 0 012-2h4M16 17l5-5-5-5M21 12H9"/></svg>
        </div>
        <p style="color:var(--red-600)">Keluar</p>
        <div class="menu-chev"><svg viewBox="0 0 24 24" style="stroke:var(--red-400)"><polyline points="9,18 15,12 9,6"/></svg></div>
      </div>
    </div>
    <div style="height:80px"></div>
  </div>

  <!-- Bottom Nav -->
  <div class="bottom-nav" id="mainNav">
    <div class="nav-item active" id="nav-beranda" onclick="switchTab('beranda')">
      <svg viewBox="0 0 24 24"><path d="M3 9l9-7 9 7v11a2 2 0 01-2 2H5a2 2 0 01-2-2z"/><polyline points="9,22 9,12 15,12 15,22"/></svg>
      <span>Beranda</span>
    </div>
    <div class="nav-item" id="nav-jadwal" onclick="switchTab('jadwal')">
      <svg viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 00-2 2v16a2 2 0 002 2h12a2 2 0 002-2V8z"/><polyline points="14,2 14,8 20,8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/><polyline points="10,9 9,9 8,9"/></svg>
      <span>Pesanan</span>
      <div class="nav-badge" id="orderBadge" style="display:none">2</div>
    </div>
    <div class="nav-item" id="nav-tambah" onclick="switchTab('tambah')">
      <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="16"/><line x1="8" y1="12" x2="16" y2="12"/></svg>
      <span>Pesan</span>
    </div>
    <div class="nav-item" id="nav-profil" onclick="switchTab('profil')">
      <svg viewBox="0 0 24 24"><path d="M20 21v-2a4 4 0 00-4-4H8a4 4 0 00-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
      <span>Profil</span>
    </div>
  </div>
</div>

<!-- ===== SCREEN: DETAIL PRODUK ===== -->
<div class="screen" id="screen-detail">
  <div class="status-bar">
    <span class="time">09:41</span>
    <div class="status-icons">
      <svg viewBox="0 0 24 24"><path d="M1.5 8.5S5 4 12 4s10.5 4.5 10.5 4.5M5 12s2.5-2.5 7-2.5S19 12 19 12M8.5 15.5S10 14 12 14s3.5 1.5 3.5 1.5M12 19h.01"/></svg>
      <svg viewBox="0 0 24 24"><rect x="2" y="7" width="18" height="11" rx="2"/><path d="M22 11v3"/></svg>
    </div>
  </div>
  <div class="topbar">
    <button class="topbar-btn" onclick="goBack()" aria-label="Kembali">
      <svg viewBox="0 0 24 24"><polyline points="15,18 9,12 15,6"/></svg>
    </button>
    <div class="topbar-title" id="detailTitle">Detail Produk</div>
    <button class="topbar-btn" onclick="shareProduct()" aria-label="Bagikan">
      <svg viewBox="0 0 24 24"><circle cx="18" cy="5" r="3"/><circle cx="6" cy="12" r="3"/><circle cx="18" cy="19" r="3"/><line x1="8.59" y1="13.51" x2="15.42" y2="17.49"/><line x1="15.41" y1="6.51" x2="8.59" y2="10.49"/></svg>
    </button>
  </div>
  <div class="scroll">
    <!-- Product image -->
    <div style="height:200px;background:var(--blue-50);display:flex;align-items:center;justify-content:center;font-size:90px;position:relative" id="detailEmoji">
      💧
    </div>

    <div style="padding:16px">
      <div style="display:flex;align-items:flex-start;justify-content:space-between;margin-bottom:8px">
        <div style="flex:1">
          <div id="detailBadge" style="margin-bottom:6px"></div>
          <h2 style="font-size:20px;font-weight:700;color:var(--gray-900);margin-bottom:4px" id="detailName">AQUA Galon 19L</h2>
          <p style="font-size:13px;color:var(--gray-500)" id="detailSub">Galon isi ulang refill</p>
        </div>
        <div style="text-align:right">
          <div style="font-size:22px;font-weight:700;color:var(--blue-700)" id="detailPrice">Rp 20.000</div>
          <div style="font-size:11px;color:var(--gray-400)">per galon</div>
        </div>
      </div>

      <div style="display:flex;gap:12px;margin-bottom:16px">
        <div class="stars">★★★★★</div>
        <span style="font-size:13px;color:var(--gray-500)">4.9 (128 ulasan)</span>
        <span class="badge badge-teal" style="margin-left:auto">Stok tersedia</span>
      </div>

      <div style="background:var(--gray-50);border-radius:var(--radius-lg);padding:14px;margin-bottom:16px">
        <div style="font-size:13px;font-weight:700;color:var(--gray-800);margin-bottom:8px">Spesifikasi Produk</div>
        <div id="detailSpecs"></div>
      </div>

      <div style="background:var(--blue-50);border:1px solid var(--blue-100);border-radius:var(--radius-lg);padding:14px;margin-bottom:16px">
        <div style="display:flex;gap:12px">
          <div style="text-align:center;flex:1">
            <div style="font-size:11px;color:var(--gray-500);margin-bottom:2px">Estimasi Kirim</div>
            <div style="font-size:13px;font-weight:700;color:var(--blue-700)">⚡ 1–2 Jam</div>
          </div>
          <div style="width:1px;background:var(--blue-100)"></div>
          <div style="text-align:center;flex:1">
            <div style="font-size:11px;color:var(--gray-500);margin-bottom:2px">Jangkauan</div>
            <div style="font-size:13px;font-weight:700;color:var(--blue-700)">📍 Se-Salatiga</div>
          </div>
          <div style="width:1px;background:var(--blue-100)"></div>
          <div style="text-align:center;flex:1">
            <div style="font-size:11px;color:var(--gray-500);margin-bottom:2px">Min. Order</div>
            <div style="font-size:13px;font-weight:700;color:var(--blue-700)">1 galon</div>
          </div>
        </div>
      </div>

      <!-- Qty selector -->
      <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:16px">
        <div style="font-size:14px;font-weight:700;color:var(--gray-800)">Jumlah</div>
        <div style="display:flex;align-items:center;gap:14px">
          <button class="qty-btn" onclick="changeQty(-1)">−</button>
          <span class="qty-num" id="qtyNum">1</span>
          <button class="qty-btn" onclick="changeQty(1)">+</button>
        </div>
      </div>
      <div style="font-size:14px;font-weight:700;color:var(--gray-800);margin-bottom:16px">Total: <span id="qtyTotal" style="color:var(--blue-700)">Rp 20.000</span></div>

      <div style="display:flex;gap:10px">
        <button class="btn-outline" onclick="addToCartDetail()" style="flex:1">🛒 Keranjang</button>
        <button class="btn-primary" onclick="orderNow()" style="flex:1.5">⚡ Pesan Sekarang</button>
      </div>
    </div>
    <div style="height:24px"></div>
  </div>
</div>

<!-- ===== SCREEN: DETAIL PESANAN ===== -->
<div class="screen" id="screen-order-detail">
  <div class="status-bar">
    <span class="time">09:41</span>
    <div class="status-icons">
      <svg viewBox="0 0 24 24"><path d="M1.5 8.5S5 4 12 4s10.5 4.5 10.5 4.5M5 12s2.5-2.5 7-2.5S19 12 19 12M8.5 15.5S10 14 12 14s3.5 1.5 3.5 1.5M12 19h.01"/></svg>
      <svg viewBox="0 0 24 24"><rect x="2" y="7" width="18" height="11" rx="2"/><path d="M22 11v3"/></svg>
    </div>
  </div>
  <div class="topbar">
    <button class="topbar-btn" onclick="goBack()" aria-label="Kembali">
      <svg viewBox="0 0 24 24"><polyline points="15,18 9,12 15,6"/></svg>
    </button>
    <div class="topbar-title">Detail Pesanan</div>
    <button class="topbar-btn" onclick="showToast('Salin nomor pesanan')">
      <svg viewBox="0 0 24 24"><rect x="9" y="9" width="13" height="13" rx="2"/><path d="M5 15H4a2 2 0 01-2-2V4a2 2 0 012-2h9a2 2 0 012 2v1"/></svg>
    </button>
  </div>
  <div class="scroll">
    <!-- Order hero -->
    <div class="detail-hero" id="orderDetailHero">
      <div style="display:flex;justify-content:space-between;align-items:flex-start">
        <div>
          <div style="font-size:12px;opacity:0.75;margin-bottom:4px">No. Pesanan</div>
          <div style="font-size:14px;font-weight:700">#AGS-2024-0089</div>
        </div>
        <div id="orderDetailBadge"></div>
      </div>
      <div class="detail-meta" style="margin-top:10px">
        <span>
          <svg viewBox="0 0 24 24"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>
          14 Jun 2026 • 10.30 WIB
        </span>
        <span>
          <svg viewBox="0 0 24 24"><path d="M21 10c0 7-9 13-9 13S3 17 3 10a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg>
          Sidorejo, Salatiga
        </span>
      </div>
    </div>

    <!-- Driver info -->
    <div class="driver-card">
      <div class="driver-avatar">🏍️</div>
      <div class="driver-info">
        <p>Pak Joko Santoso</p>
        <span>⭐ 4.9 • Kurir AquaGalon</span>
        <small>Honda Beat Hitam • AB 1234 XY</small>
      </div>
      <div class="driver-actions">
        <button class="driver-btn" onclick="showToast('Menghubungi: 0812-3456-7890')" title="Hubungi">
          <svg viewBox="0 0 24 24"><path d="M22 16.92v3a2 2 0 01-2.18 2A19.79 19.79 0 013.08 4.18 2 2 0 015.06 2h3a2 2 0 012 1.72c.127.96.361 1.903.7 2.81a2 2 0 01-.45 2.11L9.09 9.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0122 16.92z"/></svg>
        </button>
        <button class="driver-btn" onclick="showToast('Membuka WhatsApp...')" title="Chat">
          <svg viewBox="0 0 24 24"><path d="M21 15a2 2 0 01-2 2H7l-4 4V5a2 2 0 012-2h14a2 2 0 012 2z"/></svg>
        </button>
      </div>
    </div>

    <!-- Tracking -->
    <div style="padding:0 16px;font-size:14px;font-weight:700;color:var(--gray-800);margin-bottom:8px">📍 Status Pengiriman</div>
    <div class="tracker">
      <div class="track-step done">
        <div class="track-dot"><svg viewBox="0 0 24 24"><polyline points="20,6 9,17 4,12"/></svg></div>
        <div class="track-content"><label>Pesanan Diterima</label><p>10:31 WIB — Pesanan kamu sudah kami terima</p></div>
      </div>
      <div class="track-step done">
        <div class="track-dot"><svg viewBox="0 0 24 24"><polyline points="20,6 9,17 4,12"/></svg></div>
        <div class="track-content"><label>Diproses</label><p>10:35 WIB — Galon sedang disiapkan</p></div>
      </div>
      <div class="track-step active">
        <div class="track-dot"><svg viewBox="0 0 24 24"><path d="M5 12h14M12 5l7 7-7 7"/></svg></div>
        <div class="track-content"><label>Sedang Dikirim</label><p>10:48 WIB — Kurir menuju lokasimu</p></div>
      </div>
      <div class="track-step">
        <div class="track-dot"><svg viewBox="0 0 24 24"><polyline points="20,6 9,17 4,12"/></svg></div>
        <div class="track-content"><label>Tiba di Tujuan</label><p>Estimasi 11:30 WIB</p></div>
      </div>
      <div class="track-step">
        <div class="track-dot"><svg viewBox="0 0 24 24"><path d="M20.84 4.61a5.5 5.5 0 00-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 00-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 000-7.78z"/></svg></div>
        <div class="track-content"><label>Selesai</label><p>Menunggu konfirmasi penerimaan</p></div>
      </div>
    </div>

    <!-- Order items -->
    <div class="divider"></div>
    <div style="padding:16px">
      <div style="font-size:14px;font-weight:700;color:var(--gray-800);margin-bottom:10px">📦 Item Pesanan</div>
      <div id="orderDetailItems"></div>
      <div style="border-top:1px solid var(--gray-200);margin-top:12px;padding-top:12px">
        <div style="display:flex;justify-content:space-between;font-size:13px;color:var(--gray-600);margin-bottom:6px"><span>Subtotal</span><span>Rp 40.000</span></div>
        <div style="display:flex;justify-content:space-between;font-size:13px;color:var(--teal-600);margin-bottom:6px"><span>Ongkir</span><span>GRATIS</span></div>
        <div style="display:flex;justify-content:space-between;font-size:16px;font-weight:700;color:var(--blue-700)"><span>Total</span><span>Rp 40.000</span></div>
      </div>
    </div>

    <div class="detail-section">
      <div class="detail-row">
        <div class="detail-icon">
          <svg viewBox="0 0 24 24"><path d="M21 10c0 7-9 13-9 13S3 17 3 10a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg>
        </div>
        <div class="detail-info">
          <label>Alamat Pengiriman</label>
          <p>Jl. Diponegoro No. 5, Sidorejo, Salatiga</p>
        </div>
      </div>
      <div class="detail-row">
        <div class="detail-icon">
          <svg viewBox="0 0 24 24"><rect x="2" y="5" width="20" height="14" rx="2"/><path d="M2 10h20"/></svg>
        </div>
        <div class="detail-info">
          <label>Metode Pembayaran</label>
          <p>COD Tunai</p>
        </div>
      </div>
      <div class="detail-row" style="border-bottom:none">
        <div class="detail-icon">
          <svg viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 00-2 2v16a2 2 0 002 2h12a2 2 0 002-2V8z"/><polyline points="14,2 14,8 20,8"/></svg>
        </div>
        <div class="detail-info">
          <label>Catatan</label>
          <p>Taruh di depan pintu, ring bel 2x</p>
        </div>
      </div>
    </div>

    <div style="padding:0 16px 24px;display:flex;gap:10px">
      <button class="btn-secondary" onclick="showToast('Memesan ulang...')" style="flex:1">🔄 Pesan Ulang</button>
      <button class="btn-danger" onclick="showToast('Hubungi CS untuk batalkan')" style="flex:1">Batalkan</button>
    </div>
  </div>
</div>

<!-- ===== SCREEN: LANGGANAN ===== -->
<div class="screen" id="screen-langganan">
  <div class="status-bar">
    <span class="time">09:41</span>
    <div class="status-icons"><svg viewBox="0 0 24 24"><rect x="2" y="7" width="18" height="11" rx="2"/><path d="M22 11v3"/></svg></div>
  </div>
  <div class="topbar">
    <button class="topbar-btn" onclick="goBack()"><svg viewBox="0 0 24 24"><polyline points="15,18 9,12 15,6"/></svg></button>
    <div class="topbar-title">Langganan Galon</div>
    <div style="width:32px"></div>
  </div>
  <div class="scroll">
    <div style="background:var(--blue-700);padding:20px 16px;color:#fff;text-align:center">
      <div style="font-size:40px;margin-bottom:10px">♻️</div>
      <h2 style="font-size:18px;font-weight:700;margin-bottom:6px">Hemat 15% dengan Berlangganan</h2>
      <p style="font-size:13px;opacity:0.85">Galon diantar otomatis tanpa perlu pesan ulang</p>
    </div>
    <div style="padding:16px">
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-bottom:16px">
        <div style="background:var(--white);border:2px solid var(--blue-400);border-radius:var(--radius-lg);padding:14px;text-align:center;cursor:pointer">
          <div style="font-size:11px;font-weight:700;color:var(--blue-700);margin-bottom:4px">POPULER</div>
          <div style="font-size:16px;font-weight:700;color:var(--gray-900);margin-bottom:2px">Mingguan</div>
          <div style="font-size:22px;font-weight:700;color:var(--blue-700)">Rp 68k</div>
          <div style="font-size:11px;color:var(--gray-400)">/bulan · 4x kirim</div>
        </div>
        <div style="background:var(--white);border:1px solid var(--gray-200);border-radius:var(--radius-lg);padding:14px;text-align:center;cursor:pointer" onclick="showToast('Pilih paket dua mingguan')">
          <div style="font-size:11px;font-weight:700;color:var(--gray-400);margin-bottom:4px">HEMAT</div>
          <div style="font-size:16px;font-weight:700;color:var(--gray-900);margin-bottom:2px">Dua Mingguan</div>
          <div style="font-size:22px;font-weight:700;color:var(--blue-700)">Rp 38k</div>
          <div style="font-size:11px;color:var(--gray-400)">/bulan · 2x kirim</div>
        </div>
      </div>
      <div style="background:var(--gray-50);border-radius:var(--radius-lg);padding:14px;margin-bottom:16px">
        <div style="font-size:13px;font-weight:700;margin-bottom:10px">✅ Keuntungan Langganan</div>
        <div style="display:flex;flex-direction:column;gap:8px">
          <div style="display:flex;align-items:center;gap:10px;font-size:13px;color:var(--gray-700)"><span style="color:var(--teal-400);font-weight:700">✓</span>Hemat 15% dari harga normal</div>
          <div style="display:flex;align-items:center;gap:10px;font-size:13px;color:var(--gray-700)"><span style="color:var(--teal-400);font-weight:700">✓</span>Tidak perlu pesan manual tiap minggu</div>
          <div style="display:flex;align-items:center;gap:10px;font-size:13px;color:var(--gray-700)"><span style="color:var(--teal-400);font-weight:700">✓</span>Gratis ongkos kirim selamanya</div>
          <div style="display:flex;align-items:center;gap:10px;font-size:13px;color:var(--gray-700)"><span style="color:var(--teal-400);font-weight:700">✓</span>Bisa jeda atau batal kapan saja</div>
        </div>
      </div>
      <div class="field">
        <label>Pilih Produk</label>
        <select class="field-select"><option>AQUA Galon 19L</option><option>Le Minerale 19L</option><option>Club 19L</option></select>
      </div>
      <div class="field">
        <label>Hari Pengiriman</label>
        <select class="field-select"><option>Senin</option><option>Selasa</option><option>Rabu</option><option>Kamis</option><option>Jumat</option><option>Sabtu</option></select>
      </div>
      <button class="btn-primary" onclick="showToast('Langganan berhasil diaktifkan! 🎉')">Aktifkan Langganan</button>
    </div>
    <div style="height:24px"></div>
  </div>
</div>

<!-- ===== MODAL: CART ===== -->
<div class="modal-bg" id="cartModal" onclick="closeCartIfBg(event)">
  <div class="modal-box">
    <div class="modal-handle"></div>
    <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:16px">
      <h3 style="font-size:17px;font-weight:700">🛒 Keranjang</h3>
      <button onclick="closeCart()" style="background:var(--gray-100);border:none;border-radius:50%;width:30px;height:30px;font-size:18px;cursor:pointer;display:flex;align-items:center;justify-content:center;color:var(--gray-600)">✕</button>
    </div>
    <div id="cartItems"></div>
    <div id="cartEmpty" style="display:none">
      <div class="empty-state" style="padding:24px">
        <div class="empty-icon">🛒</div>
        <h3>Keranjang Kosong</h3>
        <p>Tambahkan produk galon untuk mulai berbelanja</p>
      </div>
    </div>
    <div id="cartFooter" style="display:none">
      <div style="border-top:1px solid var(--gray-200);padding-top:14px;margin-top:10px">
        <div style="display:flex;justify-content:space-between;font-size:13px;color:var(--gray-600);margin-bottom:4px"><span>Subtotal</span><span id="cartSubtotal">Rp 0</span></div>
        <div style="display:flex;justify-content:space-between;font-size:13px;color:var(--teal-600);margin-bottom:10px"><span>Ongkir</span><span>GRATIS 🎉</span></div>
        <div style="display:flex;justify-content:space-between;font-size:16px;font-weight:700;color:var(--blue-700);margin-bottom:14px"><span>Total</span><span id="cartTotal">Rp 0</span></div>
        <button class="btn-primary" onclick="goCheckout()">Lanjut ke Pemesanan →</button>
      </div>
    </div>
  </div>
</div>

<!-- ===== MODAL: NOTIFIKASI ===== -->
<div class="modal-bg" id="notifModal" onclick="closeNotifIfBg(event)">
  <div class="modal-box">
    <div class="modal-handle"></div>
    <div style="display:flex;align-items:center;justify-content:space-between;margin-bottom:16px">
      <h3 style="font-size:17px;font-weight:700">🔔 Notifikasi</h3>
      <button onclick="closeNotif()" style="background:var(--gray-100);border:none;border-radius:50%;width:30px;height:30px;font-size:18px;cursor:pointer;color:var(--gray-600)">✕</button>
    </div>
    <div style="display:flex;flex-direction:column;gap:10px">
      <div style="display:flex;gap:12px;padding:12px;background:var(--blue-50);border-radius:var(--radius-md);border-left:4px solid var(--blue-700)">
        <span style="font-size:22px">📦</span>
        <div>
          <p style="font-size:13px;font-weight:700;color:var(--gray-900);margin-bottom:2px">Pesanan sedang dikirim!</p>
          <p style="font-size:12px;color:var(--gray-500)">AQUA 19L ×2 — Kurir Pak Joko sedang dalam perjalanan</p>
          <p style="font-size:11px;color:var(--gray-400);margin-top:4px">10 menit lalu</p>
        </div>
      </div>
      <div style="display:flex;gap:12px;padding:12px;background:var(--teal-50);border-radius:var(--radius-md);border-left:4px solid var(--teal-400)">
        <span style="font-size:22px">✅</span>
        <div>
          <p style="font-size:13px;font-weight:700;color:var(--gray-900);margin-bottom:2px">Pesanan berhasil diterima</p>
          <p style="font-size:12px;color:var(--gray-500)">Club 19L ×3 — Terima kasih telah berbelanja!</p>
          <p style="font-size:11px;color:var(--gray-400);margin-top:4px">2 hari lalu</p>
        </div>
      </div>
      <div style="display:flex;gap:12px;padding:12px;background:var(--amber-50);border-radius:var(--radius-md);border-left:4px solid var(--amber-400)">
        <span style="font-size:22px">💥</span>
        <div>
          <p style="font-size:13px;font-weight:700;color:var(--gray-900);margin-bottom:2px">Flash Sale! AQUA 17rb</p>
          <p style="font-size:12px;color:var(--gray-500)">Promo hari ini saja, stok terbatas!</p>
          <p style="font-size:11px;color:var(--gray-400);margin-top:4px">3 hari lalu</p>
        </div>
      </div>
    </div>
  </div>
</div>

<script>
// ===== DATA =====
const products = [
  {id:1,name:'AQUA Galon 19L',sub:'Galon isi ulang refill',price:20000,emoji:'💧',badge:'Terlaris',badgeType:'teal',stock:'Stok 48',
   specs:[['Merek','AQUA (Danone)'],['Volume','19 Liter'],['Tipe','Isi Ulang / Refill'],['Sertifikasi','BPOM, SNI, Halal MUI'],['Masa Simpan','6 bulan'],['Asal','Pegunungan Jawa Tengah']]},
  {id:2,name:'Le Minerale 19L',sub:'Galon segel pabrik',price:23000,emoji:'🌊',badge:'Promo',badgeType:'amber',stock:'Stok 22',
   specs:[['Merek','PT Mayora'],['Volume','19 Liter'],['Tipe','Segel Pabrik Baru'],['Sertifikasi','BPOM, Halal MUI'],['pH','7.4 (Alkaline)'],['Mineral','Ca, Mg, Na']]},
  {id:3,name:'Club Galon 19L',sub:'Galon isi ulang hemat',price:18000,emoji:'💦',badge:'Hemat',badgeType:'teal',stock:'Stok 35',
   specs:[['Merek','Club (ABC Group)'],['Volume','19 Liter'],['Tipe','Isi Ulang'],['Sertifikasi','BPOM, SNI'],['TDS','<50 ppm'],['Kesadahan','Sangat Rendah']]},
  {id:4,name:'Cleo Galon 15L',sub:'Ukuran medium, praktis',price:16000,emoji:'🫧',badge:'',badgeType:'',stock:'Stok 18',
   specs:[['Merek','Cleo (Sariguna)'],['Volume','15 Liter'],['Tipe','Segel Pabrik'],['Sertifikasi','BPOM, SNI, Halal'],['Cocok untuk','Kos, Kantor Kecil'],['Berat Kosong','1.1 kg']]},
  {id:5,name:'Isi Ulang Depot',sub:'Depot berlisensi Dinkes',price:10000,emoji:'🔵',badge:'Murah',badgeType:'blue',stock:'Selalu ada',
   specs:[['Tipe','Isi Ulang Depot Resmi'],['Volume','Per Galon (±19L)'],['Izin','Dinkes Kota Salatiga'],['Filter','RO + UV + Ozone'],['TDS','<30 ppm'],['Kualitas','Air Minum Premium']]},
  {id:6,name:'Dispenser Sewa',sub:'Panas-dingin, per bulan',price:35000,emoji:'🔌',badge:'Promo',badgeType:'amber',stock:'3 unit',
   specs:[['Tipe','Sewa Dispenser'],['Fitur','Panas + Dingin + Normal'],['Periode','Per Bulan'],['Antar Pasang','Gratis'],['Garansi','Diganti jika rusak'],['Brand','Miyako / Sanken']]},
];

const orders = [
  {id:'AGS-2024-0089',status:'Dikirim',statusType:'amber',items:[{emoji:'💧',name:'AQUA Galon 19L',qty:2,price:20000}],date:'14 Jun 2026',total:40000},
  {id:'AGS-2024-0085',status:'Diproses',statusType:'blue',items:[{emoji:'🌊',name:'Le Minerale 19L',qty:1,price:23000}],date:'13 Jun 2026',total:23000},
  {id:'AGS-2024-0078',status:'Selesai',statusType:'teal',items:[{emoji:'💦',name:'Club Galon 19L',qty:3,price:18000}],date:'10 Jun 2026',total:54000},
  {id:'AGS-2024-0072',status:'Selesai',statusType:'teal',items:[{emoji:'🔵',name:'Isi Ulang Depot',qty:2,price:10000}],date:'8 Jun 2026',total:20000},
];

let cart = {};
let currentProduct = null;
let currentQty = 1;
let prevScreen = 'screen-main';
let activeTab = 'beranda';
let orderFilter = 'Aktif';

// ===== CLOCK =====
function updateClock(){
  const now = new Date();
  const h = String(now.getHours()).padStart(2,'0');
  const m = String(now.getMinutes()).padStart(2,'0');
  document.querySelectorAll('.time').forEach(el=>el.textContent=h+':'+m);
}
updateClock();
setInterval(updateClock, 30000);

// ===== RENDER =====
function renderProducts(){
  const grid = document.getElementById('prodGrid');
  if(!grid) return;
  grid.innerHTML = products.map(p=>`
    <div class="prod-card" onclick="openProduct(${p.id})">
      <div class="prod-img">${p.emoji}</div>
      <div class="prod-body">
        ${p.badge?`<div class="badge badge-${p.badgeType}" style="margin-bottom:4px">${p.badge}</div>`:'<div style="height:18px"></div>'}
        <div class="prod-name">${p.name}</div>
        <div class="prod-sub">${p.sub}</div>
        <div class="prod-stock">${p.stock}</div>
        <div class="prod-footer">
          <div class="prod-price">Rp ${p.price.toLocaleString('id-ID')}</div>
          <button class="add-btn" onclick="event.stopPropagation();quickAdd(${p.id})">+</button>
        </div>
      </div>
    </div>
  `).join('');
}

function renderOrders(){
  const list = document.getElementById('orderList');
  if(!list) return;
  const filtered = orders.filter(o=>{
    if(orderFilter==='Aktif') return o.status==='Dikirim'||o.status==='Diproses';
    if(orderFilter==='Selesai') return o.status==='Selesai';
    return o.status==='Dibatalkan';
  });
  if(filtered.length===0){
    list.innerHTML=`<div class="empty-state"><div class="empty-icon">📦</div><h3>Belum ada pesanan</h3><p>Pesanan dengan status "${orderFilter}" akan muncul di sini</p></div>`;
    return;
  }
  list.innerHTML = filtered.map(o=>`
    <div class="order-card" onclick="openOrder('${o.id}')">
      <div class="order-header">
        <span class="order-id">#${o.id}</span>
        <span class="badge badge-${o.statusType}">${o.status}</span>
      </div>
      <div class="order-body">
        ${o.items.map(it=>`
          <div class="order-item-row">
            <div class="order-item-icon">${it.emoji}</div>
            <div class="order-item-info">
              <p>${it.name}</p>
              <span>${it.qty} galon × Rp ${it.price.toLocaleString('id-ID')}</span>
            </div>
          </div>`).join('')}
      </div>
      <div class="order-footer">
        <span style="font-size:12px;color:var(--gray-400)">${o.date}</span>
        <div class="order-total">Rp ${o.total.toLocaleString('id-ID')}</div>
      </div>
    </div>
  `).join('');
}

function renderOrderProdList(){
  const el = document.getElementById('orderProdList');
  if(!el) return;
  if(Object.keys(cart).length===0){
    el.innerHTML=`<div style="text-align:center;padding:16px;background:var(--gray-50);border-radius:var(--radius-md);color:var(--gray-400);font-size:13px">Keranjang kosong — tambahkan produk dari beranda 🛒</div>`;
  } else {
    el.innerHTML = Object.values(cart).map(c=>`
      <div style="display:flex;align-items:center;gap:12px;background:var(--white);border:1px solid var(--gray-200);border-radius:var(--radius-md);padding:12px">
        <div style="font-size:28px">${c.emoji}</div>
        <div style="flex:1">
          <p style="font-size:13px;font-weight:700;color:var(--gray-900)">${c.name}</p>
          <p style="font-size:12px;color:var(--gray-500)">Rp ${c.price.toLocaleString('id-ID')} × ${c.qty}</p>
        </div>
        <div style="font-size:13px;font-weight:700;color:var(--blue-700)">Rp ${(c.price*c.qty).toLocaleString('id-ID')}</div>
      </div>
    `).join('');
  }
  updateSummary();
}

function updateSummary(){
  const total = Object.values(cart).reduce((s,c)=>s+c.price*c.qty,0);
  const el1=document.getElementById('sumSubtotal'), el2=document.getElementById('sumTotal');
  if(el1) el1.textContent='Rp '+total.toLocaleString('id-ID');
  if(el2) el2.textContent='Rp '+total.toLocaleString('id-ID');
}

function renderCart(){
  const items=document.getElementById('cartItems');
  const empty=document.getElementById('cartEmpty');
  const footer=document.getElementById('cartFooter');
  if(!items) return;
  const keys=Object.keys(cart);
  if(keys.length===0){
    items.innerHTML='';
    empty.style.display='block';
    footer.style.display='none';
  } else {
    empty.style.display='none';
    footer.style.display='block';
    items.innerHTML=keys.map(id=>{
      const c=cart[id];
      return `<div class="cart-item-row">
        <div class="cart-item-emoji">${c.emoji}</div>
        <div class="cart-item-info">
          <p>${c.name}</p>
          <span>Rp ${c.price.toLocaleString('id-ID')} per galon</span>
        </div>
        <div class="qty-ctrl">
          <button class="qty-btn" onclick="cartQty(${id},-1)">−</button>
          <span class="qty-num">${c.qty}</span>
          <button class="qty-btn" onclick="cartQty(${id},1)">+</button>
        </div>
      </div>`;
    }).join('');
    const total=Object.values(cart).reduce((s,c)=>s+c.price*c.qty,0);
    const cs=document.getElementById('cartSubtotal'), ct=document.getElementById('cartTotal');
    if(cs) cs.textContent='Rp '+total.toLocaleString('id-ID');
    if(ct) ct.textContent='Rp '+total.toLocaleString('id-ID');
  }
  updateCartBadge();
}

function updateCartBadge(){
  const total=Object.values(cart).reduce((s,c)=>s+c.qty,0);
  const badge=document.getElementById('cartBadge');
  const navBadge=document.getElementById('orderBadge');
  if(badge){badge.style.display=total>0?'flex':'none';badge.textContent=total;}
}

// ===== NAVIGATION =====
function showScreen(id){
  document.querySelectorAll('.screen').forEach(s=>s.classList.remove('active'));
  document.getElementById(id).classList.add('active');
  window.scrollTo(0,0);
}

function switchTab(tab){
  activeTab=tab;
  ['beranda','jadwal','tambah','profil'].forEach(t=>{
    const el=document.getElementById('tab-'+t);
    const nav=document.getElementById('nav-'+t);
    if(el) el.style.display=t===tab?'block':'none';
    if(nav){nav.classList.toggle('active',t===tab);}
  });
  if(tab==='jadwal') renderOrders();
  if(tab==='tambah') renderOrderProdList();
}

function goBack(){
  showScreen(prevScreen);
  if(prevScreen==='screen-main') switchTab(activeTab);
}

// ===== AUTH =====
function doLogin(){showToast('Login berhasil! Selamat datang 👋');setTimeout(()=>{showScreen('screen-main');switchTab('beranda');renderProducts();document.getElementById('orderBadge').style.display='flex';},500);}
function doLogout(){showScreen('screen-login');}
function showRegister(){showScreen('screen-register');}
function showLogin(){showScreen('screen-login');}
function togglePass(){const el=document.getElementById('loginPass');el.type=el.type==='password'?'text':'password';}

// ===== PRODUCTS =====
function openProduct(id){
  const p=products.find(x=>x.id===id);
  currentProduct=p;
  currentQty=1;
  prevScreen='screen-main';
  document.getElementById('detailTitle').textContent=p.name;
  document.getElementById('detailEmoji').textContent=p.emoji;
  document.getElementById('detailName').textContent=p.name;
  document.getElementById('detailSub').textContent=p.sub;
  document.getElementById('detailPrice').textContent='Rp '+p.price.toLocaleString('id-ID');
  const badgeEl=document.getElementById('detailBadge');
  badgeEl.innerHTML=p.badge?`<span class="badge badge-${p.badgeType}">${p.badge}</span>`:'';
  document.getElementById('qtyNum').textContent=1;
  document.getElementById('qtyTotal').textContent='Rp '+p.price.toLocaleString('id-ID');
  document.getElementById('detailSpecs').innerHTML=p.specs.map(([k,v])=>`
    <div style="display:flex;justify-content:space-between;font-size:13px;padding:6px 0;border-bottom:1px solid var(--gray-200)">
      <span style="color:var(--gray-500)">${k}</span>
      <span style="font-weight:600;color:var(--gray-800)">${v}</span>
    </div>`).join('');
  showScreen('screen-detail');
}

function changeQty(d){
  currentQty=Math.max(1,Math.min(10,currentQty+d));
  document.getElementById('qtyNum').textContent=currentQty;
  document.getElementById('qtyTotal').textContent='Rp '+(currentProduct.price*currentQty).toLocaleString('id-ID');
}

function addToCartDetail(){
  addToCart(currentProduct,currentQty);
  showToast(currentProduct.name+' ditambahkan ke keranjang! 🛒');
}

function orderNow(){
  addToCart(currentProduct,currentQty);
  showScreen('screen-main');
  switchTab('tambah');
}

function quickAdd(id){
  const p=products.find(x=>x.id===id);
  addToCart(p,1);
  showToast(p.name+' ditambahkan! 🎉');
}

function addToCart(p,qty){
  if(cart[p.id]) cart[p.id].qty+=qty;
  else cart[p.id]={...p,qty};
  updateCartBadge();
}

function shareProduct(){showToast('Link produk disalin! 🔗');}

// ===== CART =====
function showCart(){
  renderCart();
  document.getElementById('cartModal').classList.add('open');
}
function closeCart(){document.getElementById('cartModal').classList.remove('open');}
function closeCartIfBg(e){if(e.target===document.getElementById('cartModal'))closeCart();}

function cartQty(id,d){
  if(!cart[id]) return;
  cart[id].qty+=d;
  if(cart[id].qty<=0) delete cart[id];
  renderCart();
  renderOrderProdList();
}

function goCheckout(){
  closeCart();
  showScreen('screen-main');
  switchTab('tambah');
}

// ===== ORDERS =====
function filterOrder(el,status){
  orderFilter=status;
  document.querySelectorAll('#tab-jadwal .chip').forEach(c=>c.classList.remove('on'));
  el.classList.add('on');
  renderOrders();
}

function openOrder(id){
  prevScreen='screen-main';
  const o=orders.find(x=>x.id===id);
  const hero=document.getElementById('orderDetailHero');
  const badge=document.getElementById('orderDetailBadge');
  badge.innerHTML=`<span class="badge badge-${o.statusType}" style="font-size:11px;padding:5px 12px">${o.status}</span>`;
  const itemsEl=document.getElementById('orderDetailItems');
  itemsEl.innerHTML=o.items.map(it=>`
    <div style="display:flex;align-items:center;gap:12px;margin-bottom:10px">
      <div style="font-size:32px">${it.emoji}</div>
      <div style="flex:1">
        <p style="font-size:13px;font-weight:700">${it.name}</p>
        <span style="font-size:12px;color:var(--gray-500)">${it.qty} galon</span>
      </div>
      <div style="font-size:13px;font-weight:700;color:var(--blue-700)">Rp ${(it.price*it.qty).toLocaleString('id-ID')}</div>
    </div>`).join('');
  showScreen('screen-order-detail');
}

// ===== SUBMIT ORDER =====
function submitOrder(){
  if(Object.keys(cart).length===0){showToast('Keranjang masih kosong! Tambah produk dulu');return;}
  showToast('🎉 Pesanan berhasil! Kurir segera menghubungimu');
  cart={};
  updateCartBadge();
  setTimeout(()=>{switchTab('jadwal');},1000);
}

// ===== CHIPS =====
function filterCat(el){
  document.querySelectorAll('#categoryChips .chip').forEach(c=>c.classList.remove('on'));
  el.classList.add('on');
  showToast('Menampilkan: '+el.textContent);
}

// ===== NOTIF =====
function showNotif(){document.getElementById('notifModal').classList.add('open');}
function closeNotif(){document.getElementById('notifModal').classList.remove('open');}
function closeNotifIfBg(e){if(e.target===document.getElementById('notifModal'))closeNotif();}

// ===== LANGGANAN =====
function showLangganan(){prevScreen='screen-main';showScreen('screen-langganan');}

// ===== TOAST =====
let toastTimer;
function showToast(msg){
  const t=document.getElementById('toast');
  t.textContent=msg;t.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer=setTimeout(()=>t.classList.remove('show'),2500);
}

// ===== INIT =====
renderProducts();
document.getElementById('orderBadge').style.display='none';
</script>
</body>
</html>
