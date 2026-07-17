# Chiu-chiu-chiu
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Orbita Market — Bản demo minh bạch</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@600;700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
  :root{
    --navy: #10233F;
    --navy-2: #16315A;
    --orange: #FF6B1A;
    --orange-2: #FF8A4C;
    --bg: #F3F5F8;
    --card: #FFFFFF;
    --ink: #1B2333;
    --ink-soft: #6B7385;
    --line: #E7EAF0;
    --green: #1AA36A;
    --blue: #2C6BE0;
    --red: #E24C4C;
    --radius: 18px;
  }
  *{box-sizing:border-box;}
  body{
    margin:0; background:var(--bg); color:var(--ink);
    font-family:'Inter',sans-serif;
    display:flex; justify-content:center;
  }
  #app{
    width:100%; max-width:430px; min-height:100vh;
    background:var(--card);
    position:relative;
    display:flex; flex-direction:column;
    box-shadow:0 0 40px rgba(16,35,63,0.08);
  }
  .screen{ display:none; flex:1; flex-direction:column; padding-bottom:78px; }
  .screen.active{ display:flex; }

  /* ---------- LOGIN ---------- */
  #login.screen.active{ justify-content:center; padding:40px 28px; }
  .brand{
    font-family:'Poppins',sans-serif; font-weight:800; font-size:30px;
    color:var(--orange); text-align:center; letter-spacing:-0.5px;
  }
  .brand-sub{ text-align:center; color:var(--ink-soft); font-size:13px; margin-top:4px; letter-spacing:1.5px; text-transform:uppercase;}
  .welcome-title{ font-family:'Poppins',sans-serif; font-weight:700; font-size:22px; text-align:center; margin:28px 0 4px; }
  .welcome-sub{ text-align:center; color:var(--ink-soft); font-size:14px; margin-bottom:28px;}
  .field{
    display:flex; align-items:center; gap:10px;
    border:1.5px solid var(--line); border-radius:12px;
    padding:14px 16px; margin-bottom:14px; background:#FAFBFC;
  }
  .field input{ border:none; background:transparent; outline:none; width:100%; font-size:15px; font-family:'Inter',sans-serif;}
  .field svg{ flex-shrink:0; opacity:0.5; }
  .btn-primary{
    width:100%; border:none; border-radius:12px; padding:15px;
    background:linear-gradient(135deg,var(--orange),var(--orange-2));
    color:#fff; font-weight:700; font-size:15px; letter-spacing:0.5px;
    cursor:pointer; font-family:'Inter',sans-serif;
  }
  .link-row{ text-align:center; margin-top:18px; font-size:13.5px; color:var(--ink-soft);}
  .link-row a{ color:var(--orange); font-weight:600; text-decoration:none;}
  .notice{
    margin-top:24px; background:#FFF3EA; border:1px solid #FFDCC0; border-radius:12px;
    padding:12px 14px; font-size:12.5px; color:#8A4A10; line-height:1.5;
  }

  /* ---------- HEADER (home) ---------- */
  .topbar{
    background:linear-gradient(135deg,var(--navy),var(--navy-2));
    padding:18px 20px 22px; color:#fff;
  }
  .topbar .brand{ color:#fff; text-align:left; font-size:22px;}
  .hero-banner{
    margin:0 20px -30px; border-radius:16px; overflow:hidden; position:relative; height:150px;
    background:linear-gradient(160deg,#3a5a3f,#1c2f22);
  }
  .hero-banner::after{
    content:"ORBITA MARKET"; position:absolute; left:16px; bottom:14px; color:#fff;
    font-family:'Poppins',sans-serif; font-weight:800; font-size:22px; letter-spacing:1px;
  }
  .content{ padding:44px 20px 20px; }
  .desc-text{ text-align:center; color:var(--ink-soft); font-size:13.5px; line-height:1.6; margin-bottom:18px;}
  .cta-blue{
    width:100%; border:none; border-radius:14px; padding:16px;
    background:var(--blue); color:#fff; font-weight:700; font-size:16px;
    letter-spacing:1px; cursor:pointer; margin-bottom:18px;
  }
  .stats-card{
    background:#F6F8FC; border:1px solid var(--line); border-radius:16px; padding:18px;
  }
  .stats-card h4{ display:flex; align-items:center; gap:8px; margin:0 0 14px; font-size:14.5px; color:var(--blue);}
  .stat-row{ text-align:center; margin-bottom:16px; }
  .stat-row .label{ font-size:12.5px; color:var(--ink-soft); margin-bottom:2px;}
  .
