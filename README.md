# quiztuduytinhtoan
<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tư duy Tính toán — Đề thi luyện tập</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;500;600;700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#0d1117;
  --panel:#11161d;
  --card:#161b22;
  --border:#30363d;
  --border-soft:#21262d;
  --text:#e6edf3;
  --text-dim:#8b949e;
  --accent:#58a6ff;
  --accent-soft:#1f3a5f;
  --good:#3fb950;
  --good-soft:#0d2818;
  --bad:#f85149;
  --bad-soft:#2d1214;
  --amber:#d29922;
  --mono:'JetBrains Mono', monospace;
  --sans:'Inter', sans-serif;
}
*{box-sizing:border-box; margin:0; padding:0;}
body{
  background:var(--bg);
  color:var(--text);
  font-family:var(--sans);
  min-height:100vh;
  line-height:1.5;
}
body::before{
  content:"";
  position:fixed; inset:0;
  background-image: radial-gradient(circle at 1px 1px, rgba(255,255,255,0.025) 1px, transparent 0);
  background-size: 22px 22px;
  pointer-events:none;
  z-index:0;
}
.app{ position:relative; z-index:1; max-width:760px; margin:0 auto; padding:24px 20px 80px; }

/* ===== top bar ===== */
.topbar{
  display:flex; align-items:center; justify-content:space-between;
  margin-bottom:20px; gap:12px; flex-wrap:wrap;
}
.brand{ display:flex; align-items:center; gap:10px; }
.brand .dot{ width:10px; height:10px; border-radius:50%; background:var(--good); box-shadow:0 0 8px var(--good); flex-shrink:0;}
.brand-text{ font-family:var(--mono); font-size:13px; color:var(--text-dim); }
.brand-text b{ color:var(--text); font-weight:600; }
.timer-badge{
  font-family:var(--mono); font-size:12px; color:var(--text-dim);
  background:var(--card); border:1px solid var(--border); border-radius:6px;
  padding:5px 10px;
}

/* ===== progress trace ===== */
.trace-wrap{ margin-bottom:28px; }
.trace-line{
  font-family:var(--mono); font-size:11.5px; color:var(--text-dim);
  display:flex; justify-content:space-between; margin-bottom:8px;
}
.trace-line .answered{ color:var(--accent); }
.trace-bar{
  display:flex; gap:2px; height:6px; border-radius:4px; overflow:hidden;
  background:var(--border-soft);
}
.trace-seg{ flex:1; background:var(--border-soft); transition:background .2s; }
.trace-seg.filled{ background:var(--accent); }
.trace-seg.current{ background:var(--text); }

/* ===== card ===== */
.card{
  background:var(--card);
  border:1px solid var(--border);
  border-radius:10px;
  padding:22px 22px 20px;
  margin-bottom:18px;
}
.q-head{
  display:flex; align-items:baseline; gap:10px; margin-bottom:14px;
  font-family:var(--mono);
}
.q-prompt{ color:var(--good); font-weight:700; font-size:14px; white-space:nowrap;}
.q-num-label{ color:var(--text-dim); font-size:12px; letter-spacing:0.5px; }

.q-text{
  font-size:16px; font-weight:500; color:var(--text);
  margin-bottom:16px; white-space:pre-wrap; line-height:1.55;
}

.code-block{
  background:#0a0e14; border:1px solid var(--border-soft); border-radius:8px;
  margin-bottom:16px; overflow-x:auto;
  font-family:var(--mono); font-size:13px; line-height:1.65;
}
.code-block table{ width:100%; border-collapse:collapse; }
.code-block td.ln{
  color:#3d4451; text-align:right; padding:0 12px 0 14px; user-select:none;
  border-right:1px solid var(--border-soft); width:1%; white-space:nowrap; vertical-align:top;
}
.code-block td.code{ padding:0 14px; white-space:pre; color:#c9d1d9; vertical-align:top; }
.code-block tr:first-child td{ padding-top:10px; }
.code-block tr:last-child td{ padding-bottom:10px; }

.options{ display:flex; flex-direction:column; gap:8px; }
.opt{
  display:flex; align-items:flex-start; gap:10px;
  background:var(--panel); border:1px solid var(--border);
  border-radius:7px; padding:11px 13px; cursor:pointer;
  transition:border-color .15s, background .15s;
}
.opt:hover{ border-color:#484f58; }
.opt.selected{ border-color:var(--accent); background:var(--accent-soft); }
.opt-key{
  font-family:var(--mono); font-weight:700; font-size:12.5px; color:var(--text-dim);
  background:var(--border-soft); border-radius:4px; min-width:22px; height:22px;
  display:flex; align-items:center; justify-content:center; flex-shrink:0; margin-top:1px;
}
.opt.selected .opt-key{ background:var(--accent); color:#0d1117; }
.opt-text{ font-size:14.5px; color:var(--text); }

/* review state coloring (results view) */
.opt.review-correct{ border-color:var(--good); background:var(--good-soft); }
.opt.review-wrong{ border-color:var(--bad); background:var(--bad-soft); }
.opt.review-correct .opt-key{ background:var(--good); color:#0d1117; }
.opt.review-wrong .opt-key{ background:var(--bad); color:#0d1117; }

/* ===== nav ===== */
.navrow{ display:flex; gap:10px; justify-content:space-between; margin-top:8px;}
.btn{
  font-family:var(--mono); font-size:13px; font-weight:600;
  padding:11px 18px; border-radius:7px; border:1px solid var(--border);
  background:var(--card); color:var(--text); cursor:pointer;
  transition:border-color .15s, background .15s, transform .1s;
}
.btn:hover{ border-color:#484f58; }
.btn:active{ transform:scale(0.98); }
.btn:disabled{ opacity:0.35; cursor:not-allowed; }
.btn-primary{ background:var(--accent); border-color:var(--accent); color:#0d1117; }
.btn-primary:hover{ background:#6cb2ff; border-color:#6cb2ff; }
.btn-submit{ background:var(--good); border-color:var(--good); color:#0a1f0d; }
.btn-submit:hover{ background:#56d367; }

/* ===== grid jump nav ===== */
.jumpgrid{
  display:grid; grid-template-columns:repeat(10, 1fr); gap:6px; margin-top:18px;
}
.jcell{
  font-family:var(--mono); font-size:11.5px; font-weight:600;
  aspect-ratio:1; display:flex; align-items:center; justify-content:center;
  border-radius:5px; border:1px solid var(--border); background:var(--panel);
  color:var(--text-dim); cursor:pointer; transition:all .12s;
}
.jcell:hover{ border-color:var(--accent); }
.jcell.done{ background:var(--accent-soft); color:var(--accent); border-color:var(--accent); }
.jcell.current{ outline:2px solid var(--text); outline-offset:1px; }
.jumplabel{ font-family:var(--mono); font-size:11px; color:var(--text-dim); margin-top:14px; margin-bottom:4px;}

/* ===== intro screen ===== */
.intro{ text-align:center; padding:40px 10px 10px; }
.intro .prompt-sym{
  font-family:var(--mono); color:var(--good); font-size:13px; margin-bottom:18px; opacity:0.8;
}
.intro h1{
  font-family:var(--mono); font-size:26px; font-weight:800; color:var(--text);
  margin-bottom:10px; letter-spacing:-0.5px;
}
.intro .sub{ color:var(--text-dim); font-size:14.5px; margin-bottom:28px; line-height:1.6;}
.intro .meta-row{
  display:flex; justify-content:center; gap:22px; margin-bottom:32px; flex-wrap:wrap;
}
.meta-item{ font-family:var(--mono); }
.meta-item .num{ font-size:22px; font-weight:700; color:var(--accent); display:block; }
.meta-item .lbl{ font-size:11px; color:var(--text-dim); text-transform:uppercase; letter-spacing:0.8px; }
.start-btn{
  font-family:var(--mono); font-size:15px; font-weight:700;
  background:var(--good); color:#0a1f0d; border:none; border-radius:8px;
  padding:14px 36px; cursor:pointer; transition:transform .12s, box-shadow .15s;
  box-shadow:0 0 0 0 rgba(63,185,80,0.4);
}
.start-btn:hover{ transform:translateY(-1px); box-shadow:0 4px 14px rgba(63,185,80,0.25); }

/* ===== results screen ===== */
.results-head{ text-align:center; margin-bottom:8px; }
.run-line{ font-family:var(--mono); font-size:12.5px; color:var(--text-dim); margin-bottom:18px; text-align:center;}
.score-circle-wrap{ display:flex; justify-content:center; margin:18px 0 22px; }
.score-ring{ position:relative; width:160px; height:160px; }
.score-ring svg{ transform:rotate(-90deg); }
.score-ring-bg{ fill:none; stroke:var(--border-soft); stroke-width:10; }
.score-ring-fg{ fill:none; stroke-width:10; stroke-linecap:round; transition:stroke-dashoffset 1s ease; }
.score-center{
  position:absolute; inset:0; display:flex; flex-direction:column; align-items:center; justify-content:center;
}
.score-center .pct{ font-family:var(--mono); font-size:34px; font-weight:800; }
.score-center .frac{ font-family:var(--mono); font-size:12px; color:var(--text-dim); margin-top:2px;}
.pytest-line{
  font-family:var(--mono); font-size:14px; text-align:center; margin-bottom:24px;
}
.pytest-line .pass{ color:var(--good); font-weight:700;}
.pytest-line .fail{ color:var(--bad); font-weight:700;}

.filter-row{ display:flex; gap:8px; justify-content:center; margin-bottom:20px; flex-wrap:wrap; }
.filter-chip{
  font-family:var(--mono); font-size:12px; font-weight:600;
  padding:7px 14px; border-radius:20px; border:1px solid var(--border);
  background:var(--panel); color:var(--text-dim); cursor:pointer; transition:all .15s;
}
.filter-chip.active{ background:var(--text); color:#0d1117; border-color:var(--text); }
.filter-chip[data-f="wrong"].active{ background:var(--bad); border-color:var(--bad); color:#fff; }
.filter-chip[data-f="correct"].active{ background:var(--good); border-color:var(--good); color:#0a1f0d; }

.review-item{
  background:var(--card); border:1px solid var(--border); border-radius:10px;
  padding:20px 20px 18px; margin-bottom:14px;
}
.review-top{ display:flex; align-items:center; gap:10px; margin-bottom:12px; }
.status-pill{
  font-family:var(--mono); font-size:11px; font-weight:700; padding:3px 9px;
  border-radius:4px; text-transform:uppercase; letter-spacing:0.5px;
}
.status-pill.ok{ background:var(--good-soft); color:var(--good); border:1px solid var(--good); }
.status-pill.no{ background:var(--bad-soft); color:var(--bad); border:1px solid var(--bad); }
.review-qnum{ font-family:var(--mono); color:var(--text-dim); font-size:12.5px; }

.explain-box{
  margin-top:14px; padding:12px 14px; background:var(--panel);
  border-left:3px solid var(--accent); border-radius:0 6px 6px 0;
  font-size:13.5px; color:var(--text-dim); line-height:1.6;
}
.explain-box b{ color:var(--accent); font-family:var(--mono); }

.restart-row{ display:flex; justify-content:center; margin-top:24px; margin-bottom:10px;}

.empty-note{
  text-align:center; color:var(--text-dim); font-family:var(--mono); font-size:13px;
  padding:30px 0;
}

@media (max-width:480px){
  .jumpgrid{ grid-template-columns:repeat(8, 1fr); }
  .card{ padding:18px 16px 16px; }
  .intro h1{ font-size:21px; }
  .meta-row{ gap:14px; }
}
</style>
</head>
<body>
<div class="app" id="app"></div>

<script>
const QUIZ_DATA = // Đề thi Cuối kỳ 1 2025-2026 - Tư duy Tính toán - Đề số 1
[
{n:1, code:`def solve(data):
    result = []
    for x in data:
        if x % 2 == 0:
            result.append(x * 2)
        else:
            result.append(x * 3)
    return result

data = [int(x) for x in input().split()]
output = solve(data)
print(output)`,
q:"Khi phân tích đoạn mã trên dưới góc độ Computational Thinking, concept nào được áp dụng trọng tâm nhất?",
opts:{A:"Algorithm Design",B:"Không có đáp án đúng",C:"Abstraction",D:"Pattern Recognition",E:"Decomposition"},
correct:"A",
exp:"Đoạn mã định nghĩa một dãy bước cụ thể, rõ ràng để xử lý dữ liệu (lặp, kiểm tra điều kiện, biến đổi) — đây chính là việc thiết kế giải thuật (Algorithm Design)."},

{n:2, code:null,
q:"Lựa chọn nào mô tả đúng nhất về \"máy tính\" (so với con người) trong giải quyết vấn đề?",
opts:{A:"Máy tính chỉ nhanh hơn con người khi bài toán nhỏ, còn dữ liệu lớn thì chậm",B:"Máy tính không sáng tạo, xử lý dữ liệu lớn, rất nhanh và có độ chính xác cao",C:"Máy tính sáng tạo, trực giác tốt, nhưng xử lý dữ liệu nhỏ",D:"Máy tính sáng tạo kém, nhưng thường xuyên mắc lỗi nên phải debug liên tục",E:"Máy tính có trực giác tốt hơn con người nên thường tìm ra giải pháp tối ưu"},
correct:"B",
exp:"Máy tính không có khả năng sáng tạo hay trực giác như con người, nhưng xử lý lượng dữ liệu lớn với tốc độ và độ chính xác cao — đây là đặc điểm cơ bản trong Computational Thinking."},

{n:3, code:null,
q:"Hàm input() trong Python 3 luôn trả về dữ liệu thuộc kiểu nào?",
opts:{A:"Float",B:"Integer (int)",C:"Nó phụ thuộc vào nội dung người dùng nhập vào",D:"String (str)"},
correct:"D",
exp:"Trong Python 3, input() luôn trả về kiểu chuỗi (str), bất kể người dùng nhập gì; muốn dùng dạng số phải tự ép kiểu (ví dụ int() hoặc float())."},

{n:4, code:null,
q:"Những toán tử nào sau đây dùng để thực hiện phép chia lấy phần DƯ?",
opts:{A:"%",B:"div",C:"//",D:"/"},
correct:"A",
exp:"Toán tử % trong Python trả về phần dư của phép chia (modulo). Toán tử // là chia lấy phần nguyên, / là chia lấy giá trị thực."},

{n:5, code:null,
q:"Phát biểu nào sau đây đúng về biến cục bộ (local variable) trong Python?",
opts:{A:"Chỉ tồn tại trong suốt quá trình thực thi của hàm mà nó được khai báo.",B:"Được khai báo bên ngoài tất cả các hàm và có thể truy cập ở bất cứ đâu.",C:"Tự động trở thành biến toàn cục nếu hàm được gọi nhiều lần.",D:"Có thể được truy cập trực tiếp từ bên ngoài hàm bằng tên của nó."},
correct:"A",
exp:"Biến cục bộ (local variable) chỉ được tạo ra khi hàm chạy và bị hủy ngay khi hàm kết thúc, không thể truy cập từ bên ngoài hàm."},

{n:6, code:null,
q:"Quy tắc đặt tên biến nào sau đây là SAI trong Python?",
opts:{A:"Tên biến có thể bắt đầu bằng một chữ số.",B:"Tên biến có thể chứa các chữ cái, chữ số và dấu gạch dưới (_).",C:"Không được sử dụng các từ khóa của Python làm tên biến.",D:"Tên biến có phân biệt chữ hoa và chữ thường.",E:"Tên biến có thể bắt đầu bằng một dấu gạch dưới (_)."},
correct:"A",
exp:"Trong Python, tên biến không được phép bắt đầu bằng một chữ số — đây là quy tắc bị vi phạm (đáp án SAI cần chọn). Các phát biểu còn lại đều đúng."},

{n:7, code:`x = 5; y = 10; z = 15
res = (x < y) and (y > z) or not (x == z - 10)
print(res)`,
q:"Giá trị của biến 'res' là:",
opts:{A:"1",B:"FALSE",C:"Error",D:"TRUE"},
correct:"B",
exp:"(x<y)=True, (y>z)=False → True and False = False. (x==z-10) là (5==5)=True → not True = False. Vậy res = False or False = False."},

{n:8, code:`raining = True
freezing = False

if raining and freezing:
    print("Waterproof coat")
elif raining and (not freezing):
    print("Umbrella")
elif (not raining) and freezing:
    print("Warm coat")
else:
    print("Sweater")`,
q:"Chương trình sẽ in ra gì?",
opts:{A:"Sweater",B:"Umbrella",C:"Waterproof coat",D:"Không in ra gì",E:"Warm coat"},
correct:"B",
exp:"raining=True, freezing=False nên điều kiện đầu sai, điều kiện thứ hai (raining and not freezing) đúng → in \"Umbrella\"."},

{n:9, code:`def f(n):
    if n % 2 == 0:
        if n % 3 == 0:
            return "X"
        else:
            return "Y"
    else:
        return "Z"`,
q:"Giá trị nào của n sẽ làm hàm trả về \"Y\"?",
opts:{A:"9",B:"21",C:"18",D:"12",E:"20"},
correct:"E",
exp:"Hàm trả về \"Y\" khi n chẵn nhưng không chia hết cho 3. Trong các lựa chọn, chỉ 20 thỏa: chẵn và không chia hết cho 3."},

{n:10, code:null,
q:"Giả sử a = 5, b = 10. Điều kiện nào sau đây sẽ trả về True?",
opts:{A:"a < b and a != 5",B:"a > b or a == 5",C:"a == b",D:"not (a < b)"},
correct:"B",
exp:"a<b and a!=5 → True and False = False. a>b or a==5 → False or True = True. a==b là False. not(a<b) là not True = False. Vậy chỉ phương án 2 đúng."},

{n:11, code:`def allow_access(is_employee, has_card, is_guest, has_invite):
    if is_employee:
        if has_card:
            return True
        else:
            return False
    if is_guest:
        if has_invite:
            return True
        else:
            return False
    else:
        return False

print(allow_access(True, False, True, True))`,
q:"Luật truy cập:\nNhân viên có thẻ → được vào\nKhách có giấy mời → được vào\nCác trường hợp khác → không được vào\n\nKết quả in ra là gì, và tại sao kết quả này không đúng với yêu cầu ban đầu?",
opts:{A:"False - vì nhánh nhân viên trả về sớm, làm cho điều kiện khách không bao giờ được xét",B:"True - vì điều kiện khách có giấy mời vẫn được kiểm tra",C:"Lỗi runtime do thiếu kiểu dữ liệu",D:"True - vì cả hai điều kiện đều độc lập",E:"False - vì thiếu elif nên Python gán sai else"},
correct:"A",
exp:"Vì is_employee=True nên hàm trả về False ngay trong nhánh đầu (has_card=False) và không bao giờ chạy tới việc kiểm tra is_guest, dù khách có giấy mời thật."},

{n:12, code:`def grade(score):
    if score >= 90:
        return "A"
    elif score >= 75:
        return "B"
    elif score >= 60:
        return "C"
    else:
        return "D"`,
q:"Tập test input nào dưới đây đảm bảo *bao phủ đầy đủ các nhánh* (mỗi nhánh if/elif/else được chạy ít nhất một lần)?",
opts:{A:"[90, 80, 75, 60]",B:"[89, 80, 74, 59]",C:"[60, 60, 60, 60]",D:"[100, 0]",E:"[95, 80, 65, 40]"},
correct:"E",
exp:"[95, 80, 65, 40] cho điểm lần lượt rơi vào A (≥90), B (≥75), C (≥60), D (else) — bao phủ đủ cả 4 nhánh."},

{n:13, code:`nums = [2, 3, 5, 7, 11]
res = 0
for i, v in enumerate(nums):
    if i == 0:
        continue
    if v % nums[i-1] == 0:
        res += 10
    else:
        res += (v - nums[i-1])
print(res)`,
q:"Kết quả sau khi chạy đoạn code trên là:",
opts:{A:"13",B:"11",C:"15",D:"9",E:"7"},
correct:"D",
exp:"i=1: 3%2!=0 → res+=1; i=2: 5%3!=0 → res+=2; i=3: 7%5!=0 → res+=2; i=4: 11%7!=0 → res+=4. Tổng = 1+2+2+4 = 9."},

{n:14, code:`def incr_list(nums):
    for n in nums:
        n = n+1
    return nums

lst = [6, 0, 7]
print(incr_list(lst))`,
q:"Trong đoạn mã sau, kết quả được in ra là?",
opts:{A:"[6, 0, 7]",B:"Không in ra gì",C:"Chương trình báo lỗi",D:"[6, 0, 7, 1, 1, 1]",E:"[7, 1, 8]"},
correct:"A",
exp:"Biến n chỉ là tham chiếu tạm trong vòng lặp; gán lại n = n+1 không thay đổi phần tử trong list gốc. Vậy list nums không đổi: [6, 0, 7]."},

{n:15, code:null,
q:"Hàm range(2, 10, 3) sẽ tạo ra dãy số nào sau đây?",
opts:{A:"5, 8",B:"2, 5, 8",C:"2, 3, 4, 5, 6, 7, 8, 9",D:"2, 5, 8, 11"},
correct:"B",
exp:"range(2, 10, 3) bắt đầu từ 2, bước nhảy 3, dừng trước 10: 2, 5, 8 (11 vượt quá 10 nên không có)."},

{n:16, code:`data = 'a1b2c3d4'
res = ''
for char in data:
    if char.isdigit():
        res += str(int(char) * 2)
    else:
        res += char.upper()
print(res)`,
q:"Hàm xử lý chuỗi sau trả về kết quả gì?",
opts:{A:"a2b4c6d8",B:"A1B2C3D4",C:"ABCD",D:"A2B4C6D8"},
correct:"D",
exp:"Mỗi chữ cái được viết hoa, mỗi chữ số được nhân 2: a→A, 1→2, b→B, 2→4, c→C, 3→6, d→D, 4→8. Kết quả: A2B4C6D8."},

{n:17, code:`def add(x, L=[]):
    if L is None:
        L = []
    L.append(x)
    return L

print(add(1), add(2), add(3))`,
q:"Kết quả sau khi chạy đoạn code trên là:",
opts:{A:"Error",B:"[1] [1, 2] [1, 2, 3]",C:"[1] [2] [3]",D:"1 2 3",E:"[1, 2, 3]"},
correct:"B",
exp:"Tham số mặc định L=[] chỉ được tạo một lần và dùng chung cho mọi lần gọi hàm (mutable default argument) — list bị cộng dồn qua các lần gọi, in ra [1] [1, 2] [1, 2, 3]."},

{n:18, code:`s = 0
for i in range(1, 4):
    s += i
print(s)`,
q:"Kết quả của đoạn code sau là gì?",
opts:{A:"10",B:"6",C:"12",D:"3"},
correct:"B",
exp:"range(1,4) cho 1, 2, 3. Tổng s = 1+2+3 = 6."},

{n:19, code:`nums = [6, 0, 7]
for n in nums:
    n = n + 1
print(nums)`,
q:"Chương trình in ra gì?",
opts:{A:"[6, 0, 7, 1]",B:"[7, 1, 8]",C:"[6, 0, 7]",D:"Báo lỗi vì không thể cộng 1 cho phần tử trong list",E:"[6, 1, 7]"},
correct:"C",
exp:"Biến n chỉ là một tham chiếu cục bộ trong vòng lặp, gán lại n không làm thay đổi các phần tử thực trong list. List nums vẫn giữ nguyên [6, 0, 7]."},

{n:20, code:`x = (i for i in range(3))
for i in x:
    print(i)
for i in x:
    print(i)`,
q:"Kết quả sau khi thực hiện chương trình sau:",
opts:{A:"0 1 2",B:"Error",C:"0 1 2 0 1 2",D:"Không đáp án nào đúng"},
correct:"A",
exp:"x là generator, chỉ có thể duyệt qua một lần. Vòng lặp đầu in 0, 1, 2; vòng lặp thứ hai không in gì vì generator đã cạn. Vậy chương trình chỉ in ra 0 1 2."},

{n:21, code:`def check_value(n):
    """Kiểm tra số n.
    Trả về True nếu n là số dương, ngược lại False."""
    return n > 0`,
q:"Khẳng định nào sau đây về việc kiểm thử hàm này là đúng?",
opts:{A:"Hàm trên sẽ gây lỗi AssertionError nếu ta truyền vào số 0",B:"assert check_value(-1) == True sẽ không gây ra lỗi",C:"Câu lệnh assert check_value(10) sẽ trả về kết quả là None ra màn hình",D:"assert check_value(5) == True sẽ không gây ra lỗi",E:"Docstring của hàm không cung cấp thông tin về giá trị trả về"},
correct:"D",
exp:"check_value(5) trả về True (vì 5>0), nên assert check_value(5) == True luôn đúng, không gây lỗi. Các phương án khác đều sai theo logic của hàm."},

{n:22, code:null,
q:"Phát biểu nào mô tả đúng nhất về *specification* (đặc tả) của một hàm?",
opts:{A:"Đặc tả mô tả hàm *làm gì* (hành vi), thường viết dưới dạng docstring: tham số, kết quả trả về, và điều kiện liên quan.",B:"Đặc tả chỉ cần viết sau khi đã code xong để \"cho đẹp\".",C:"Đặc tả chỉ gồm tên hàm và danh sách tham số (không cần mô tả).",D:"Đặc tả mô tả *cách* cài đặt chi tiết từng dòng lệnh trong hàm.",E:"Đặc tả là một file riêng, không liên quan đến docstring."},
correct:"A",
exp:"Specification tập trung vào hành vi (input, output, điều kiện) — \"làm gì\", không phải \"làm như thế nào\" (đó là cài đặt/implementation)."},

{n:23, code:`def writer():
    title = 'Sir'
    name = (lambda x: title + ' ' + x)
    return name

who = writer()
print(who('Arthur'))`,
q:"Đâu là output đoạn mã sau:",
opts:{A:"Arthur Sir",B:"Arthur",C:"Không đáp án đúng",D:"Sir Arthur"},
correct:"D",
exp:"Hàm lambda closure giữ tham chiếu tới biến title = 'Sir' từ hàm writer(). Khi gọi who('Arthur'), kết quả là 'Sir' + ' ' + 'Arthur' = 'Sir Arthur'."},

{n:24, code:`text = input
result = text.lower
print(result)`,
q:"Yêu cầu: Nhập một chuỗi từ bàn phím, chuyển toàn bộ thành chữ thường, rồi in ra.\n\nXét đoạn mã trên, kết quả thực thi đoạn mã in ra là gì?",
opts:{A:"In ra một object hàm - sai vì không gọi hàm",B:"In ra chuỗi người dùng nhập ở dạng chữ thường - đúng yêu cầu",C:"Không in gì",D:"In ra chuỗi người dùng nhập - sai vì thiếu .lower()",E:"Lỗi TypeError do lower không nhận tham số"},
correct:"A",
exp:"text = input (thiếu dấu ()) chỉ gán đối tượng hàm input, không gọi hàm. Tương tự result = text.lower chỉ gán method object, không thực thi. print(result) in ra một bound method object, không phải chuỗi đã xử lý."},

{n:25, code:`def power(base, exp):
    if exp == 0: return 1
    if exp < 0: return 1 / power(base, -exp)
    return base * power(base, exp - 1)

# Test cases
assert power(2, 3) == 8        # Dòng 1
assert power(5, 0) == 1        # Dòng 2
assert power(2, -1) == 0.5     # Dòng 3
assert power(-2, 2) == -4      # Dòng 4
assert power(10, 2) == 100     # Dòng 5`,
q:"Phân tích đoạn mã dưới đây. Khi thực thi, chương trình sẽ dừng lại (tung ra AssertionError) ở dòng nào?",
opts:{A:"Không có dòng nào, tất cả các test đều vượt qua.",B:"Dòng 3",C:"Dòng 5",D:"Dòng 4",E:"Dòng 1"},
correct:"D",
exp:"power(-2, 2) tính đúng ra 4 (vì (-2)*(-2)=4), không phải -4 như assert kỳ vọng. Vậy chương trình dừng và báo lỗi tại Dòng 4."},

{n:26, code:`total={}
def insert(items):
    if items in total:
        total[items] += 1
    else:
        total[items] = 1

insert('Apple')
insert('Ball')
insert('Apple')
print(len(total))`,
q:"Kết quả thực hiện đoạn mã sau:",
opts:{A:"1",B:"2",C:"0",D:"3"},
correct:"B",
exp:"'Apple' và 'Ball' là 2 khóa khác nhau trong dict total (lần insert thứ 3 chỉ tăng giá trị của khóa 'Apple' đã có). Vậy len(total) = 2."},

{n:27, code:`counts = {"apple": 1, "banana": 2}

for fruit in counts:
    if counts[fruit] > 1:
        counts["orange"] = 3
    else:
        counts[fruit] += 1

print(len(counts))`,
q:"Kết quả khi thực thi đoạn mã này là gì?",
opts:{A:"In ra 3",B:"Chương trình chạy vô hạn (Infinite loop)",C:"Chương trình báo lỗi RuntimeError: dictionary changed size during iteration",D:"In ra 2",E:"Chương trình báo lỗi KeyError: 'orange'"},
correct:"C",
exp:"Khi đang lặp qua \"banana\" (giá trị 2 > 1), chương trình thêm khóa mới \"orange\" vào dict ngay trong lúc vòng lặp đang chạy trên counts — Python cấm thay đổi kích thước dict khi đang iterate, gây lỗi RuntimeError."},

{n:28, code:`s = {1, 2, 3}
t = {3, 4}
print(s & t)`,
q:"Kết quả của đoạn code sau là gì?",
opts:{A:"Lỗi cú pháp",B:"{1, 2, 3, 4}",C:"{1, 2, 4}",D:"{3}"},
correct:"D",
exp:"Toán tử & giữa hai set trả về phần giao (intersection). Giao của {1,2,3} và {3,4} chỉ có phần tử 3 chung, nên kết quả là {3}."},

{n:29, code:`d = {"a": 1, "b": 2}
print(d.get("c", 0))`,
q:"Chương trình in ra gì?",
opts:{A:"None",B:"\"c\"",C:"Báo lỗi TypeError",D:"Báo lỗi KeyError",E:"0"},
correct:"E",
exp:"dict.get(key, default) trả về giá trị mặc định nếu key không tồn tại, không gây lỗi. Vì \"c\" không có trong d, hàm trả về 0."},

{n:30, code:`my_list = [10, 20, 30, 40, 50]`,
q:"Cách nào sau đây sẽ lấy ra được đoạn [20, 30, 40]?",
opts:{A:"my_list[2:5]",B:"my_list[1:4]",C:"my_list[1:-2]",D:"my_list[1:3]"},
correct:"B",
exp:"my_list[1:4] lấy các phần tử từ chỉ số 1 đến trước chỉ số 4, tức [20, 30, 40] — đúng yêu cầu."},

{n:31, code:`def update_record(rec):
    rec['status'] = 'Active'
    rec = {'id': 99, 'status': 'Pending'}
    rec['status'] = 'Closed'

my_record = {'id': 1}
update_record(my_record)
print(my_record.get('status'))`,
q:"Kết quả in ra màn hình của đoạn code sau là gì?",
opts:{A:"Pending",B:"None",C:"Active",D:"Closed"},
correct:"C",
exp:"Dòng đầu sửa trực tiếp dict gốc (my_record['status']='Active'). Dòng sau gán rec = {...} mới chỉ làm rec trỏ tới một dict khác trong bộ nhớ, không ảnh hưởng tới my_record gốc. Vậy my_record['status'] vẫn là 'Active'."},

{n:32, code:null,
q:"Cho mảng số nguyên A = [29, 10, 14, 37, 13]. Nếu sử dụng thuật toán Sắp xếp chọn (Selection Sort) để sắp xếp mảng theo thứ tự tăng dần, trạng thái của mảng sau 2 lần hoán đổi (swaps) đầu tiên là gì?",
opts:{A:"[10, 13, 14, 29, 37]",B:"[10, 13, 14, 37, 29]",C:"[10, 14, 29, 13, 37]",D:"[10, 13, 29, 37, 14]",E:"[10, 29, 14, 37, 13]"},
correct:"B",
exp:"Lần 1: tìm min toàn mảng (10) đổi với vị trí 0 → [10, 29, 14, 37, 13]. Lần 2: tìm min trong phần còn lại (13) đổi với vị trí 1 (29) → [10, 13, 14, 37, 29]."},

{n:33, code:null,
q:"Đâu là phát biểu đúng về Linear search (tìm kiếm tuyến tính)?",
opts:{A:"Duyệt từng phần tử cho tới khi gặp mục tiêu hoặc hết danh sách",B:"Chỉ dùng cho danh sách đã sắp xếp",C:"Luôn có độ phức tạp O(log n)",D:"Luôn nhanh hơn tìm kiếm nhị phân (binary search)"},
correct:"A",
exp:"Linear search kiểm tra tuần tự từng phần tử của danh sách theo thứ tự cho đến khi tìm thấy mục tiêu hoặc duyệt hết danh sách. Nó không yêu cầu danh sách phải được sắp xếp và có độ phức tạp O(n), không phải O(log n)."},

{n:34, code:`def merge(left, right):
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] < right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    return result

def merge_sort(arr):
    if len(arr) <= 1:
        return arr
    mid = len(arr) // 2
    left = merge_sort(arr[:mid])
    right = merge_sort(arr[mid:])
    return merge(left, right)

print(merge_sort([3, 1, 4, 2]))`,
q:"Yêu cầu: Sắp xếp danh sách số theo thứ tự tăng dần bằng merge sort. Kết quả in ra là gì?",
opts:{A:"[1, 3, 4, 2] - sai do chia mảng sai",B:"[1] - sai vì các phần tử còn thừa không được ghép",C:"[3, 4] - sai vì chỉ ghép nửa đầu",D:"Lỗi IndexError",E:"[1, 2, 3, 4] - đúng với merge sort"},
correct:"B",
exp:"Hàm merge() thiếu bước thêm các phần tử còn dư của left hoặc right vào result sau khi vòng while kết thúc. Vì vậy nhiều phần tử bị mất, kết quả cuối cùng chỉ còn [1] thay vì [1, 2, 3, 4]."},

{n:35, code:`def bs(arr, target):
    lo, hi = 0, len(arr) - 1
    while lo < hi:
        mid = (lo + hi) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            lo = mid + 1
        else:
            hi = mid
    return -1`,
q:"Cho đoạn mã sau (giả sử arr đã tăng dần). Hàm trên sai trong trường hợp nào?",
opts:{A:"Trả về sai khi target ở giữa mảng",B:"Trả về sai khi mảng có số âm",C:"Không sai, luôn đúng với mảng tăng dần",D:"Trả về sai khi mảng có phần tử trùng nhau",E:"Trả về sai khi target đúng bằng phần tử cuối cùng của mảng"},
correct:"E",
exp:"Điều kiện vòng lặp là lo < hi (không phải <=), nên khi target nằm ở vị trí cuối mảng (lo = hi), vòng lặp không chạy và hàm trả về -1 sai, dù phần tử đó thực sự có trong mảng."},

{n:36, code:`def merge(left, right):
    result = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] < right[j]:
            result.append(left[i])
            i += 1
        else:
            result.append(right[j])
            j += 1
    # [VỊ TRÍ LỖI]
    return result`,
q:"Đoạn mã này có một lỗi logic ẩn khiến kết quả trả về bị thiếu dữ liệu. Đó là lỗi gì?",
opts:{A:"Thiếu việc thêm các phần tử còn dư của mảng left hoặc right vào result.",B:"Biến i và j không được khởi tạo lại bằng 0 bên trong hàm.",C:"Kết quả result phải được sắp xếp lại bằng hàm sort().",D:"Vòng lặp while bị sai điều kiện, phải là or thay vì and.",E:"Phép so sánh left[i] < right[j] làm thuật toán không ổn định (unstable)."},
correct:"A",
exp:"Khi một trong hai mảng left hoặc right hết phần tử trước, vòng while kết thúc nhưng mảng còn lại vẫn còn phần tử chưa được thêm vào result. Đây chính là bug ở câu 34 trước đó."},

{n:37, code:`class SmartDevice:
    def __init__(self, brand, price):
        brand = brand        # Dòng 1
        self.price = price   # Dòng 2

    def display(self):
        print(f"Brand: {self.brand}, Price: {self.price}") # Dòng 3

phone = SmartDevice("UET-Phone", 500)
phone.display()`,
q:"Chương trình báo lỗi AttributeError: 'SmartDevice' object has no attribute 'brand'. Lỗi nằm ở dòng nào?",
opts:{A:"Dòng khởi tạo phone: Thiếu tham số truyền vào.",B:"Dòng 2: Không được gán trực tiếp giá trị vào self.price.",C:"Dòng 3: F-string không hỗ trợ truy cập thuộc tính đối tượng.",D:"Tên lớp SmartDevice không được viết hoa chữ cái đầu.",E:"Dòng 1: Thiếu từ khóa self. để tạo thuộc tính cho đối tượng."},
correct:"E",
exp:"Ở Dòng 1, brand = brand chỉ gán lại biến tham số cục bộ, không tạo thuộc tính self.brand cho đối tượng. Vì thiếu self., khi display() truy cập self.brand sẽ báo lỗi AttributeError."},

{n:38, code:`class Dog:
    kind = 'canine' # Class variable
    def __init__(self, name):
        self.name = name

d1 = Dog('Fido')
d2 = Dog('Buddy')
d1.kind = 'wolf'
print(d1.kind, d2.kind)`,
q:"Biến Class (Class Variable) vs Biến Instance:",
opts:{A:"canine wolf",B:"canine canine",C:"wolf wolf",D:"wolf canine"},
correct:"D",
exp:"d1.kind = 'wolf' tạo một thuộc tính instance mới riêng cho d1, không ảnh hưởng tới biến class kind dùng chung. d2 vẫn dùng biến class gốc 'canine'. Kết quả: wolf canine."},

{n:39, code:`class Test:
    def __init__(self, a="Hello World"):
        self.a = a
    def display(self):
        print(self.a)

obj = Test()
obj.display()`,
q:"Đoạn mã Python sau sẽ cho ra kết quả gì?",
opts:{A:"Không hiển thị gì",B:"Chương trình báo lỗi vì hàm tạo không thể có các tham số mặc định.",C:"\"Hello World\"",D:"Chương trình có chức năng hiển thị lỗi nhưng không có tham số."},
correct:"C",
exp:"Tham số a có giá trị mặc định \"Hello World\". Khi tạo obj = Test() không truyền tham số, self.a nhận giá trị mặc định, nên display() in ra \"Hello World\"."},

{n:40, code:`class A:
    def f(self):
        return "A"

class B(A):
    def f(self):
        return "B"

x = B()
print(x.f())`,
q:"Đoạn code sau có kết quả là gì?",
opts:{A:"B",B:"Lỗi vì B kế thừa A không được ghi đè",C:"In cả \"A\" và \"B\"",D:"A"},
correct:"A",
exp:"Lớp B kế thừa A và ghi đè (override) phương thức f(). Khi gọi x.f() với x là instance của B, Python ưu tiên dùng phương thức của lớp con B, kết quả in ra \"B\"."},

{n:41, code:`def fact(n):
    if n == 0: return 1
    return n * fact(n-1)

print(fact(4) - fact(3))`,
q:"Hàm tính giai thừa sử dụng đệ quy (Recursion). Kết quả là:",
opts:{A:"18",B:"20",C:"24",D:"6"},
correct:"A",
exp:"fact(4) = 4*3*2*1 = 24, fact(3) = 3*2*1 = 6. Kết quả: 24 - 6 = 18."},

{n:42, code:`def calculate(data):
    total = 0
    for item in data:
        if isinstance(item, list):
            total += calculate(item)
        else:
            total += 1
    return total`,
q:"Cho hàm đệ quy xử lý danh sách lồng nhau (Nested List) như sau. Kết quả của calculate([1, [2, [3, 4]], 5]) là bao nhiêu?",
opts:{A:"4",B:"3",C:"15",D:"5",E:"10"},
correct:"D",
exp:"Hàm đếm tổng số phần tử không phải list (đệ quy đi sâu vào các list con). Danh sách [1, [2, [3, 4]], 5] có tổng cộng 5 phần tử cuối không phải list: 1, 2, 3, 4, 5. Kết quả: 5."},

{n:43, code:`def is_palindrome(s):
    if len(s) <= 1:
        return True
    if s[0] == s[-1]:
        return is_palindrome(s[1:-1])`,
q:"Hàm kiểm tra chuỗi đối xứng này gặp một lỗi logic (Bug) khiến nó trả về None trong một số trường hợp. Lỗi nằm ở đâu?",
opts:{A:"Phép so sánh s[0] == s[-1] chỉ đúng với kiểu số, không đúng với kiểu chuỗi.",B:"Trường hợp cơ sở (base case) sai, phải là len(s) == 0.",C:"Hàm không thể xử lý chuỗi có độ dài lẻ.",D:"Thiếu lệnh return False khi s[0] != s[-1].",E:"Lệnh gọi đệ quy is_palindrome(s[1:-1]) sai chỉ số cắt chuỗi."},
correct:"D",
exp:"Khi s[0] != s[-1], hàm không có nhánh else và không trả về gì (ngầm trả về None) — thiếu câu lệnh return False để xử lý trường hợp chuỗi không đối xứng."},

{n:44, code:`try:
    x = int("abc")
    print("Converted")
except:
    print("Error")
print("Done")`,
q:"Chương trình in ra gì?",
opts:{A:"Error",B:"Done rồi Error",C:"Converted",D:"Error rồi Done",E:"Chương trình dừng ngay"},
correct:"D",
exp:"int(\"abc\") gây lỗi ValueError, được except bắt và in \"Error\". Sau khối try/except, chương trình tiếp tục in \"Done\". Kết quả: Error rồi Done."},

{n:45, code:`def f():
    try:
        return 1 / 0
    except ZeroDivisionError:
        return 42
    finally:
        print("DONE")

print(f())`,
q:"Chương trình in ra gì?",
opts:{A:"DONE, rồi 42",B:"Báo lỗi và không in gì",C:"DONE, 42, rồi in lại DONE",D:"42, rồi DONE"},
correct:"A",
exp:"1/0 gây lỗi ZeroDivisionError, except bắt và return 42. Trước khi hàm thực sự trả về, khối finally luôn được chạy nên in \"DONE\" trước, sau đó print(f()) in 42. Kết quả: DONE rồi 42."},

{n:46, code:`def divide(a, b):
    try:
        result = a / b
        print("Result is", result)
    except ZeroDivisionError:
        print("Error: Cannot divide by zero.")
    finally:
        print("Cleaning up and completing")

res = divide(10, 0)
print(res)`,
q:"Kết quả in ra là gì?",
opts:{A:"Result is 0, Cleaning up and completing, 0",B:"Cleaning up and completing, None",C:"Error: Cannot divide by zero., Cleaning up and completing, None",D:"Báo lỗi ZeroDivisionError và chương trình dừng",E:"Error: Cannot divide by zero."},
correct:"C",
exp:"10/0 gây lỗi ZeroDivisionError, in \"Error: Cannot divide by zero.\", sau đó finally in \"Cleaning up and completing\". Hàm divide() không có return nào nên trả về None, và print(res) in None."},

{n:47, code:`try:
    x = int("abc")
except ValueError:
    x = 0
finally:
    x = x + 1
print(x)`,
q:"Kết quả của đoạn mã sau là gì?",
opts:{A:"Abc1",B:"0",C:"None",D:"Lỗi (ValueError)",E:"1"},
correct:"E",
exp:"int(\"abc\") gây lỗi ValueError, except gán x = 0. Khối finally luôn chạy, thực hiện x = x + 1 = 1. Kết quả in ra: 1."},

{n:48, code:null,
q:"Giả sử file có nội dung đúng như sau:\nABC\nDEF\nNếu con trỏ file đang ở đầu file, phát biểu nào sau đây đúng?",
opts:{A:"f.read(1) trả về \"A\"",B:"f.readline() trả về \"AB\"",C:"f.readline() trả về \"DEF\"",D:"f.read(1) trả về \"ABC\"",E:"f.read(1) trả về số 1"},
correct:"A",
exp:"f.read(1) đọc đúng 1 ký tự từ vị trí con trỏ hiện tại. Vì con trỏ ở đầu file, ký tự đầu tiên là \"A\", nên f.read(1) trả về \"A\"."},

{n:49, code:`fo = open("foo.txt", "rw+")
print("Name of the file: ", fo.name)

for index in range(5):
    line = fo.next()
    print("Line No %d - %s" % (index, line))

fo.close()`,
q:"Chọn đáp án đúng khi thực hiện đoạn mã sau:",
opts:{A:"Syntax Error",B:"Compilation Error",C:"Không có đáp án đúng",D:"Displays Output"},
correct:"C",
exp:"Đoạn mã có 2 lỗi: chế độ mở file \"rw+\" không hợp lệ trong Python (phải là \"r+\"), và file object trong Python 3 không có phương thức .next() (đó là cú pháp Python 2; Python 3 dùng next(fo) hoặc lặp trực tiếp). Vì đây là lỗi runtime (ValueError/AttributeError), không phải lỗi cú pháp hay lỗi biên dịch, nên \"Không có đáp án đúng\" là lựa chọn chính xác nhất."},

{n:50, code:`f = open('test.txt', 'w+')
f.write('0123456789')
f.seek(5)
print(f.read(3))
f.close()`,
q:"Con trỏ file (File Pointer) hoạt động thế nào?",
opts:{A:"12",B:"456",C:"567",D:"789"},
correct:"C",
exp:"Sau khi viết chuỗi '0123456789', f.seek(5) di chuyển con trỏ tới vị trí chỉ số 5 (ký tự '5'). f.read(3) đọc 3 ký tự kể từ đó: '5', '6', '7' → kết quả \"567\"."},
];

const TOTAL = QUIZ_DATA.length;
let state = {
  screen: 'intro', // intro | quiz | results
  current: 0,
  answers: {}, // {questionIndex: 'A'}
  filter: 'all'
};

function el(html){
  const d = document.createElement('div');
  d.innerHTML = html.trim();
  return d.firstChild;
}

function escapeHtml(str){
  return str.replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
}

function renderCode(code){
  if(!code) return '';
  const lines = code.split('\n');
  const rows = lines.map((line, i) =>
    `<tr><td class="ln">${i+1}</td><td class="code">${escapeHtml(line)}</td></tr>`
  ).join('');
  return `<div class="code-block"><table>${rows}</table></div>`;
}

function renderIntro(){
  return `
  <div class="intro">
    <div class="prompt-sym">$ python3 de_ck1_2025_2026.py --mode=practice</div>
    <h1>Tư duy Tính toán</h1>
    <div class="sub">Đề thi Cuối kỳ 1 · 2025–2026 · Đề số 1<br>Làm hết bài rồi nộp — kết quả &amp; giải thích hiện sau khi submit.</div>
    <div class="meta-row">
      <div class="meta-item"><span class="num">${TOTAL}</span><span class="lbl">câu hỏi</span></div>
      <div class="meta-item"><span class="num">∞</span><span class="lbl">thời gian</span></div>
      <div class="meta-item"><span class="num">A–E</span><span class="lbl">trắc nghiệm</span></div>
    </div>
    <button class="start-btn" onclick="startQuiz()">▸ run_quiz()</button>
  </div>`;
}

function renderTrace(){
  const answeredCount = Object.keys(state.answers).length;
  let segs = '';
  for(let i=0;i<TOTAL;i++){
    let cls = 'trace-seg';
    if(i === state.current) cls += ' current';
    else if(state.answers[i] !== undefined) cls += ' filled';
    segs += `<div class="${cls}"></div>`;
  }
  return `
  <div class="trace-wrap">
    <div class="trace-line">
      <span>Câu <b style="color:var(--text)">${state.current+1}</b> / ${TOTAL}</span>
      <span class="answered">${answeredCount}/${TOTAL} đã trả lời</span>
    </div>
    <div class="trace-bar">${segs}</div>
  </div>`;
}

function renderQuestion(){
  const q = QUIZ_DATA[state.current];
  const selected = state.answers[state.current];
  const optsHtml = Object.entries(q.opts).map(([key,text])=>{
    const isSel = selected === key;
    return `
    <div class="opt ${isSel?'selected':''}" onclick="selectAnswer('${key}')">
      <div class="opt-key">${key}</div>
      <div class="opt-text">${escapeHtml(text)}</div>
    </div>`;
  }).join('');

  return `
  ${renderTrace()}
  <div class="card">
    <div class="q-head">
      <span class="q-prompt">&gt;&gt;&gt;</span>
      <span class="q-num-label">Câu ${String(q.n).padStart(2,'0')}</span>
    </div>
    <div class="q-text">${escapeHtml(q.q)}</div>
    ${renderCode(q.code)}
    <div class="options">${optsHtml}</div>
  </div>
  <div class="navrow">
    <button class="btn" onclick="prevQ()" ${state.current===0?'disabled':''}>← Câu trước</button>
    ${state.current === TOTAL-1
      ? `<button class="btn btn-submit" onclick="trySubmit()">Nộp bài ✓</button>`
      : `<button class="btn btn-primary" onclick="nextQ()">Câu tiếp →</button>`}
  </div>
  <div class="jumplabel">Đi tới câu khác</div>
  <div class="jumpgrid">
    ${QUIZ_DATA.map((qq,i)=>{
      let cls='jcell';
      if(state.answers[i]!==undefined) cls+=' done';
      if(i===state.current) cls+=' current';
      return `<div class="${cls}" onclick="goTo(${i})">${i+1}</div>`;
    }).join('')}
  </div>
  `;
}

function computeScore(){
  let correct = 0;
  QUIZ_DATA.forEach((q,i)=>{ if(state.answers[i] === q.correct) correct++; });
  return correct;
}

function renderResults(){
  const correct = computeScore();
  const wrong = TOTAL - correct;
  const pct = Math.round((correct/TOTAL)*100);
  const circumference = 2*Math.PI*70;
  const offset = circumference * (1 - correct/TOTAL);
  const color = pct >= 80 ? 'var(--good)' : pct >= 50 ? 'var(--amber)' : 'var(--bad)';

  let items = QUIZ_DATA.map((q,i)=>{
    const ans = state.answers[i];
    const isCorrect = ans === q.correct;
    return {q, i, ans, isCorrect};
  });

  if(state.filter === 'wrong') items = items.filter(x=>!x.isCorrect);
  if(state.filter === 'correct') items = items.filter(x=>x.isCorrect);

  const reviewHtml = items.length ? items.map(({q,i,ans,isCorrect})=>{
    const optsHtml = Object.entries(q.opts).map(([key,text])=>{
      let cls = 'opt';
      if(key === q.correct) cls += ' review-correct';
      else if(key === ans && !isCorrect) cls += ' review-wrong';
      return `
      <div class="${cls}">
        <div class="opt-key">${key}</div>
        <div class="opt-text">${escapeHtml(text)}</div>
      </div>`;
    }).join('');

    return `
    <div class="review-item">
      <div class="review-top">
        <span class="status-pill ${isCorrect?'ok':'no'}">${isCorrect?'PASS':'FAIL'}</span>
        <span class="review-qnum">Câu ${String(q.n).padStart(2,'0')}${ans?` · bạn chọn ${ans}`:' · chưa trả lời'}</span>
      </div>
      <div class="q-text" style="font-size:14.5px; margin-bottom:12px;">${escapeHtml(q.q)}</div>
      ${renderCode(q.code)}
      <div class="options">${optsHtml}</div>
      <div class="explain-box"><b>$ giải thích</b><br>${escapeHtml(q.exp)}</div>
    </div>`;
  }).join('') : `<div class="empty-note">// không có câu nào trong bộ lọc này</div>`;

  return `
  <div class="results-head">
    <div class="prompt-sym" style="font-family:var(--mono); color:var(--text-dim); font-size:12px; margin-bottom:14px;">$ pytest de_ck1_2025_2026.py -v</div>
  </div>
  <div class="score-circle-wrap">
    <div class="score-ring">
      <svg width="160" height="160" viewBox="0 0 160 160">
        <circle class="score-ring-bg" cx="80" cy="80" r="70"/>
        <circle class="score-ring-fg" cx="80" cy="80" r="70"
          stroke="${color}"
          stroke-dasharray="${circumference}"
          stroke-dashoffset="${offset}"/>
      </svg>
      <div class="score-center">
        <span class="pct" style="color:${color}">${pct}%</span>
        <span class="frac">${correct} / ${TOTAL}</span>
      </div>
    </div>
  </div>
  <div class="pytest-line">
    <span class="pass">${correct} passed</span>${wrong>0?`, <span class="fail">${wrong} failed</span>`:''} <span style="color:var(--text-dim)">in 1 run</span>
  </div>

  <div class="filter-row">
    <div class="filter-chip ${state.filter==='all'?'active':''}" data-f="all" onclick="setFilter('all')">Tất cả (${TOTAL})</div>
    <div class="filter-chip ${state.filter==='wrong'?'active':''}" data-f="wrong" onclick="setFilter('wrong')">Sai (${wrong})</div>
    <div class="filter-chip ${state.filter==='correct'?'active':''}" data-f="correct" onclick="setFilter('correct')">Đúng (${correct})</div>
  </div>

  ${reviewHtml}

  <div class="restart-row">
    <button class="btn" onclick="restartQuiz()">↻ Làm lại từ đầu</button>
  </div>
  `;
}

function render(){
  const app = document.getElementById('app');
  if(state.screen === 'intro') app.innerHTML = renderIntro();
  else if(state.screen === 'quiz') app.innerHTML = topbarHtml() + renderQuestion();
  else if(state.screen === 'results') app.innerHTML = topbarHtml(true) + renderResults();
  window.scrollTo({top:0, behavior:'instant'});
}

function topbarHtml(isResults){
  return `
  <div class="topbar">
    <div class="brand">
      <div class="dot"></div>
      <div class="brand-text"><b>tu_duy_tinh_toan</b> · CK1 2025-2026</div>
    </div>
    ${isResults ? '' : `<div class="timer-badge">không giới hạn giờ</div>`}
  </div>`;
}

function startQuiz(){ state.screen='quiz'; state.current=0; render(); }
function selectAnswer(key){ state.answers[state.current]=key; render(); }
function nextQ(){ if(state.current < TOTAL-1){ state.current++; render(); } }
function prevQ(){ if(state.current > 0){ state.current--; render(); } }
function goTo(i){ state.current=i; render(); }
function setFilter(f){ state.filter=f; render(); }

function trySubmit(){
  const unanswered = TOTAL - Object.keys(state.answers).length;
  if(unanswered > 0){
    const goAhead = confirm(`Bạn còn ${unanswered} câu chưa trả lời. Vẫn nộp bài?`);
    if(!goAhead) return;
  }
  state.screen = 'results';
  state.filter = 'all';
  render();
}

function restartQuiz(){
  state = { screen:'intro', current:0, answers:{}, filter:'all' };
  render();
}

render();
</script>
</body>
</html>
