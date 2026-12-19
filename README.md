<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Chọn bài ôn tập</title>
<style>
  body {
    margin: 0;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(135deg, #e0f2fe, #ede9fe);
    font-family: 'Segoe UI', Arial, sans-serif;
  }
  .card {
    background: #fff;
    border-radius: 20px;
    padding: 40px 32px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.12);
    text-align: center;
    max-width: 420px;
    width: 90%;
  }
  h1 {
    margin-top: 0;
    font-size: 1.4rem;
    color: #1e293b;
  }
  .btn {
    display: block;
    text-decoration: none;
    margin: 16px 0;
    padding: 18px;
    border-radius: 14px;
    font-size: 1.1rem;
    font-weight: 600;
    color: #fff;
    transition: transform 0.15s ease;
  }
  .btn:active { transform: scale(0.97); }
  .vatly { background: linear-gradient(135deg, #3b82f6, #2563eb); }
  .hoahoc { background: linear-gradient(135deg, #f97316, #ea580c); }
</style>
</head>
<body>
  <div class="card">
    <h1>📚 Chọn bài ôn tập</h1>
    <a class="btn vatly" href="index.html">📘 Ôn tập Vật lý</a>
    <a class="btn hoahoc" href="index1.html">🧪 Ôn tập Hóa học</a>
  </div>
</body>
</html>
