<?php
/*
Simple Student Lookup and Admin Panel
Single-file PHP app using MySQL (PDO).

Setup:
1. Create a MySQL database (e.g. `school_db`).
2. Run the SQL below to create the students table.
3. Edit DB configuration below ($DB_HOST, $DB_NAME, $DB_USER, $DB_PASS).
4. Place this file on a PHP-enabled server (e.g. XAMPP, LAMP) and open it in browser.

SQL to create table (run in your MySQL client):

CREATE TABLE `students` (
  `id` INT AUTO_INCREMENT PRIMARY KEY,
  `student_id` VARCHAR(50) NOT NULL,
  `name` VARCHAR(200) NOT NULL,
  `class` VARCHAR(50) DEFAULT NULL,
  `section` VARCHAR(50) DEFAULT NULL,
  `email` VARCHAR(150) DEFAULT NULL,
  `notes` TEXT DEFAULT NULL,
  `created_at` TIMESTAMP DEFAULT CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;

Optional: create an admin user in a separate table or change ADMIN_PASSWORD below.
*/

// ---------- CONFIGURATION ----------
$DB_HOST = '127.0.0.1';
$DB_NAME = 'school_db';
$DB_USER = 'root';
$DB_PASS = ''; // set your password

// Simple admin password (change it!). You can also implement a proper admin-users table.
define('ADMIN_PASSWORD', 'ChangeMe123'); // change to a strong password
// -----------------------------------

session_start();

try {
    $pdo = new PDO("mysql:host=$DB_HOST;dbname=$DB_NAME;charset=utf8mb4", $DB_USER, $DB_PASS);
    $pdo->setAttribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
} catch (Exception $e) {
    die('Database connection failed: ' . htmlspecialchars($e->getMessage()));
}

// Simple router
$action = $_GET['action'] ?? '';

function h($s){ return htmlspecialchars($s, ENT_QUOTES | ENT_SUBSTITUTE, 'UTF-8'); }

// Admin login
if ($action === 'admin_login' && $_SERVER['REQUEST_METHOD'] === 'POST'){
    $pass = $_POST['password'] ?? '';
    if (hash_equals(ADMIN_PASSWORD, $pass)){
        $_SESSION['is_admin'] = true;
        header('Location: ?action=admin'); exit;
    } else {
        $error = 'كلمة السر غلط، حاول تاني.';
    }
}

// Admin logout
if ($action === 'logout'){
    session_destroy();
    header('Location: ./'); exit;
}

// Add student (admin only)
if ($action === 'add_student' && $_SERVER['REQUEST_METHOD'] === 'POST'){
    if (empty($_SESSION['is_admin'])) { die('ممنوع'); }
    $student_id = trim($_POST['student_id'] ?? '');
    $name = trim($_POST['name'] ?? '');
    $class = trim($_POST['class'] ?? '');
    $section = trim($_POST['section'] ?? '');
    $email = trim($_POST['email'] ?? '');
    $notes = trim($_POST['notes'] ?? '');

    if ($name === ''){ $add_error = 'لازم تدخل اسم الطالب.'; }
    else {
        $stmt = $pdo->prepare("INSERT INTO students (student_id, name, class, section, email, notes) VALUES (?, ?, ?, ?, ?, ?)");
        $stmt->execute([$student_id, $name, $class, $section, $email, $notes]);
        $add_success = 'تم إضافة الطالب بنجاح.';
    }
}

// Search students by name (visitor)
$results = [];
if ($_SERVER['REQUEST_METHOD'] === 'GET' && isset($_GET['q'])){
    $q = trim($_GET['q']);
    if ($q !== ''){
        // search by name or student_id, case-insensitive
        $stmt = $pdo->prepare("SELECT * FROM students WHERE name LIKE CONCAT('%', ?, '%') OR student_id LIKE CONCAT('%', ?, '%') ORDER BY created_at DESC LIMIT 50");
        $stmt->execute([$q, $q]);
        $results = $stmt->fetchAll(PDO::FETCH_ASSOC);
    }
}

?><!doctype html><html lang="ar">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width,initial-scale=1">
    <title>نظام بيانات الطلاب</title>
    <style>
        body{font-family: Tahoma, Arial; background:#f4f6f8; color:#222; padding:20px}
        .container{max-width:900px;margin:0 auto;background:#fff;padding:20px;border-radius:8px;box-shadow:0 6px 18px rgba(0,0,0,0.06)}
        h1{margin:0 0 12px;font-size:22px}
        form{margin:12px 0}
        input, textarea, select{width:100%;padding:8px;border:1px solid #ccc;border-radius:6px;margin-top:6px}
        label{font-weight:600}
        .row{display:grid;grid-template-columns:1fr 1fr;gap:10px}
        .btn{display:inline-block;padding:8px 14px;border-radius:6px;border:none;cursor:pointer}
        .btn-primary{background:#0b76ef;color:#fff}
        .btn-muted{background:#eee}
        .card{padding:12px;border-radius:8px;border:1px solid #eee;margin-top:10px}
        .small{font-size:13px;color:#666}
        .topright{position:absolute;right:20px;top:20px}
        .flex{display:flex;gap:8px;align-items:center}
    </style>
</head>
<body>
<div class="container">
    <div class="flex topright">
        <?php if (!empty($_SESSION['is_admin'])): ?>
            <a class="btn btn-muted" href="?action=admin">لوحة التحكم</a>
            <a class="btn" href="?action=logout">خروج</a>
        <?php else: ?>
            <a class="btn btn-muted" href="?action=admin_login">تسجيل أدمن</a>
        <?php endif; ?>
    </div><h1>ابحث عن طالب</h1>
<p class="small">اكتب اسم الطالب أو رقم الطالب واضغط بحث لعرض بياناته.</p>

<form method="get" action=".">
    <input name="q" placeholder="اكتب اسم الطالب هنا" value="<?= isset($_GET['q'])? h($_GET['q']) : '' ?>">
    <div style="margin-top:8px"><button class="btn btn-primary">بحث</button></div>
</form>

<?php if (isset($results)): ?>
    <?php if (count($results) === 0 && isset($_GET['q']) && trim($_GET['q'])!==''): ?>
        <div class="card">مفيش نتايج للبحث.</div>
    <?php endif; ?>
    <?php foreach ($results as $row): ?>
        <div class="card">
            <strong>الاسم:</strong> <?= h($row['name']) ?> <br>
            <strong>رقم الطالب:</strong> <?= h($row['student_id']) ?> <br>
            <strong>الصف:</strong> <?= h($row['class']) ?> <br>
            <strong>الشعبة:</strong> <?= h($row['section']) ?> <br>
            <strong>البريد:</strong> <?= h($row['email']) ?> <br>
            <strong>ملاحظات:</strong> <?= nl2br(h($row['notes'])) ?> <br>
            <span class="small">سجل في: <?= h($row['created_at']) ?></span>
        </div>
    <?php endforeach; ?>
<?php endif; ?>

<!-- Admin area -->
<?php if ($action === 'admin_login' && empty($_SESSION['is_admin'])): ?>
    <h2>تسجيل دخول الأدمن</h2>
    <?php if (!empty($error)) echo '<div class="card">'.h($error).'</div>'; ?>
    <form method="post" action="?action=admin_login">
        <label>كلمة السر</label>
        <input type="password" name="password">
        <div style="margin-top:8px"><button class="btn btn-primary">دخول</button></div>
    </form>
<?php endif; ?>

<?php if (!empty($_SESSION['is_admin']) && $action === 'admin'): ?>
    <h2>لوحة الأدمن - إضافة طالب</h2>
    <?php if (!empty($add_error)) echo '<div class="card">'.h($add_error).'</div>'; ?>
    <?php if (!empty($add_success)) echo '<div class="card">'.h($add_success).'</div>'; ?>

    <form method="post" action="?action=add_student">
        <div class="row">
            <div>
                <label>رقم الطالب (اختياري)</label>
                <input name="student_id">
            </div>
            <div>
                <label>الصف</label>
                <input name="class">
            </div>
        </div>
        <label>اسم الطالب</label>
        <input name="name">
        <div class="row">
            <div>
                <label>الشعبة</label>
                <input name="section">
            </div>
            <div>
                <label>البريد الإلكتروني</label>
                <input name="email" type="email">
            </div>
        </div>
        <label>ملاحظات</label>
        <textarea name="notes" rows="4"></textarea>
        <div style="margin-top:8px"><button class="btn btn-primary">إضافة الطالب</button></div>
    </form>

    <h3 style="margin-top:20px">آخر 20 طالب</h3>
    <?php
        $last = $pdo->query("SELECT * FROM students ORDER BY created_at DESC LIMIT 20")->fetchAll(PDO::FETCH_ASSOC);
        foreach ($last as $r){
            echo '<div class="card">'.h($r['name']).' — '.h($r['student_id']).'<br><span class="small">'.h($r['created_at']).'</span></div>';
        }
    ?>
<?php endif; ?>

<hr style="margin-top:20px">
<p class="small">مُصمّم بسرعة — لو عايز أزود خصائص زي تعديل/حذف، CSV import/export، أو صفحة مستخدم خاصة كل طالب قولي و أعملها لك.</p>

</div>
</body>
</html># elzhraa
طلاب الزهراء
