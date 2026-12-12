
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>KU Referee Booking</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <header class="navbar">
    <div class="logo">KU</div>
    <div>
      <h2>KU Referee Booking</h2>
      <p>ระบบจองผู้ตัดสินกีฬา</p>
    </div>
  </header>

  <main class="container">

    <section id="authSection" class="card">
      <h1 id="formTitle">สมัครสมาชิก</h1>
      <p class="subtitle">ระบบจองผู้ตัดสินกีฬา มหาวิทยาลัยเกษตรศาสตร์</p>

      <div class="tabs">
        <button onclick="showRegister()" id="registerTab" class="active">
          สมัครสมาชิก
        </button>
        <button onclick="showLogin()" id="loginTab">
          เข้าสู่ระบบ
        </button>
      </div>

      <form id="registerForm">
        <label>รหัสนิสิต</label>
        <input type="text" id="studentId" placeholder="กรอกรหัสนิสิต" required>

        <label>ชื่อ-นามสกุล</label>
        <input type="text" id="fullName" placeholder="กรอกชื่อจริงและนามสกุล" required>

        <label>ประเภทบัญชี</label>
        <select id="userRole">
          <option value="ผู้จอง">ผู้จอง</option>
          <option value="ผู้ตัดสิน">ผู้ตัดสิน</option>
          <option value="ผู้ดูแลระบบ">ผู้ดูแลระบบ</option>
        </select>

        <label>รหัสผ่าน</label>
        <input type="password" id="registerPassword" placeholder="กำหนดรหัสผ่าน" required minlength="4">

        <button type="submit" class="main-btn">สมัครสมาชิก</button>
      </form>

      <form id="loginForm" class="hidden">
        <label>รหัสนิสิต</label>
        <input type="text" id="loginId" placeholder="กรอกรหัสนิสิต" required>

        <label>รหัสผ่าน</label>
        <input type="password" id="loginPassword" placeholder="กรอกรหัสผ่าน" required>

        <button type="submit" class="main-btn">เข้าสู่ระบบ</button>
      </form>

      <p id="message"></p>
    </section>

    <section id="dashboard" class="card hidden">
      <h1>ยินดีต้อนรับ</h1>
      <h2 id="userName"></h2>
      <p id="userRole"></p>

      <div id="dashboardContent"></div>

      <button onclick="logout()" class="logout-btn">
        ออกจากระบบ
      </button>
    </section>

  </main>

  <footer>
    KU Referee Booking | Kasetsart University
  </footer>

  <script src="script.js"></script>
</body>
</html>
