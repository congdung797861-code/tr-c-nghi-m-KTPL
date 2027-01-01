# tr-c-nghi-m-KTPL<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Quizizz GDKT&PL — Trắc nghiệm & Đúng/Sai</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />
  <style>
    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
    }
    .quiz-card {
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }
  </style>
</head>
<body class="bg-slate-950 text-slate-100 min-h-screen antialiased selection:bg-indigo-500 selection:text-white">
  <!-- Thanh điều hướng trên cùng -->
  <header class="sticky top-0 z-30 bg-slate-900/90 backdrop-blur border-b border-slate-800">
    <div class="max-w-5xl mx-auto px-4 py-3 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-indigo-500 via-purple-500 to-fuchsia-500 flex items-center justify-center font-extrabold text-white shadow-lg">
          Q
        </div>
        <div>
          <h1 class="text-base sm:text-lg font-bold tracking-tight text-white">Quizizz GDKT&amp;PL</h1>
          <p class="text-xs text-slate-400">TN: Bài 2, 4, 5 (CĐ3), 7 (CĐ5), 8 (CĐ6) • Đ/S: Bài 1, 3, 7 (CĐ5), 8 (CĐ6) (Bỏ tự luận)</p>
        </div>
      </div>

      <!-- Nút tắt/mở tự động qua câu + điều khiển -->
      <div class="flex flex-wrap items-center gap-2">
        <button
          id="btnToggleAutoAdvance"
          type="button"
          class="px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold border transition flex items-center gap-2 bg-emerald-500/15 border-emerald-400/40 text-emerald-300 hover:bg-emerald-500/25"
          title="Bật/tắt tự động chuyển sang câu tiếp theo sau khi chọn đáp án"
        >
          <span id="autoAdvanceDot" class="w-2.5 h-2.5 rounded-full bg-emerald-400"></span>
          <span id="autoAdvanceLabel">Tự động qua câu: BẬT</span>
        </button>

        <button
          id="btnHome"
          type="button"
          class="px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 transition"
        >
          Cài đặt
        </button>
      </div>
    </div>
  </header>

  <main class="max-w-5xl mx-auto px-4 py-6">
    <!-- Thông báo lỗi / trạng thái (thay thế alert) -->
    <div id="toastBox" class="hidden mb-4 px-4 py-3 rounded-xl bg-amber-500/15 border border-amber-400/40 text-amber-200 text-sm"></div>

    <!-- Màn hình cài đặt & bắt đầu -->
    <section id="setupScreen" class="space-y-6">
      <div class="rounded-2xl bg-gradient-to-br from-slate-900 via-slate-900 to-indigo-950/60 border border-slate-800 p-5 sm:p-7 shadow-xl">
        <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-4">
          <div>
            <span class="inline-flex items-center px-2.5 py-1 rounded-lg text-xs font-semibold bg-indigo-500/20 text-indigo-300 border border-indigo-400/30 mb-2">
              Đã lọc theo yêu cầu • Giữ nguyên đề cương
            </span>
            <h2 class="text-xl sm:text-2xl font-extrabold text-white">Ôn tập Trắc nghiệm &amp; Đúng/Sai</h2>
            <p class="text-sm text-slate-300 mt-1">
              Với dạng <strong class="text-white">Đúng/Sai</strong>: chỉ cần <strong class="text-emerald-300">tích lên các ý Đúng</strong>, ý Sai không cần tích. Khi chọn sai sẽ hiển thị ngay đáp án đúng.
            </p>
          </div>
          <div class="flex items-center gap-3 shrink-0">
            <div class="px-4 py-2.5 rounded-xl bg-slate-950/70 border border-slate-800 text-center">
              <div id="totalFilteredCount" class="text-2xl font-extrabold text-indigo-400">0</div>
              <div class="text-[11px] uppercase tracking-wider text-slate-400">Câu hỏi</div>
            </div>
          </div>
        </div>

        <!-- Tùy chọn xáo trộn & chế độ -->
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3 mt-6">
          <label class="flex items-center justify-between gap-3 p-3.5 rounded-xl bg-slate-950/60 border border-slate-800 cursor-pointer hover:border-slate-700">
            <span class="text-sm font-medium text-slate-200">Xáo thứ tự câu</span>
            <input id="optShuffleQuestions" type="checkbox" checked class="w-5 h-5 accent-indigo-500 rounded" />
          </label>

          <label class="flex items-center justify-between gap-3 p-3.5 rounded-xl bg-slate-950/60 border border-slate-800 cursor-pointer hover:border-slate-700">
            <span class="text-sm font-medium text-slate-200">Xáo đáp án TN</span>
            <input id="optShuffleOptions" type="checkbox" checked class="w-5 h-5 accent-indigo-500 rounded" />
          </label>

          <label class="flex items-center justify-between gap-3 p-3.5 rounded-xl bg-slate-950/60 border border-slate-800 cursor-pointer hover:border-slate-700">
            <span class="text-sm font-medium text-slate-200">Tự động qua câu</span>
            <input id="optAutoAdvance" type="checkbox" checked class="w-5 h-5 accent-emerald-500 rounded" />
          </label>

          <div class="flex items-center justify-between gap-2 p-3.5 rounded-xl bg-slate-950/60 border border-slate-800">
            <span class="text-sm font-medium text-slate-200">Trễ (giây)</span>
            <select id="optDelaySec" class="bg-slate-900 border border-slate-700 rounded-lg px-2 py-1 text-sm text-white">
              <option value="1200">1.2s</option>
              <option value="1800" selected>1.8s</option>
              <option value="2500">2.5s</option>
              <option value="3500">3.5s</option>
            </select>
          </div>
        </div>

        <!-- Bộ lọc nhóm câu hỏi -->
        <div class="mt-6 grid grid-cols-1 md:grid-cols-2 gap-4">
          <div class="p-4 rounded-xl bg-slate-950/60 border border-slate-800">
            <div class="flex items-center justify-between mb-2">
              <h3 class="text-sm font-bold text-indigo-300">Trắc nghiệm (Bài 2, 4, 5 (CĐ3), 7 [CĐ5], 8 [CĐ6])</h3>
              <button id="btnSelectAllMcq" type="button" class="text-xs text-indigo-400 hover:underline">Chọn tất cả</button>
            </div>
            <div id="filterMcqList" class="flex flex-wrap gap-2"></div>
          </div>

          <div class="p-4 rounded-xl bg-slate-950/60 border border-slate-800">
            <div class="flex items-center justify-between mb-2">
              <h3 class="text-sm font-bold text-fuchsia-300">Đúng/Sai (Bài 1, 3, 7 [CĐ5], 8 [CĐ6])</h3>
              <button id="btnSelectAllTf" type="button" class="text-xs text-fuchsia-400 hover:underline">Chọn tất cả</button>
            </div>
            <div id="filterTfList" class="flex flex-wrap gap-2"></div>
          </div>
        </div>

        <!-- Bảng thống kê số lượng câu hỏi theo từng bài -->
        <div class="mt-4 p-4 rounded-xl bg-slate-950/60 border border-slate-800">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
            <h3 class="text-sm font-bold text-slate-200">Thống kê số câu theo từng bài</h3>
            <div id="summaryTotals" class="text-xs text-slate-400"></div>
          </div>
          <div id="lessonBreakdownGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-2.5 text-xs"></div>
        </div>

        <div class="mt-6 flex flex-wrap items-center justify-between gap-4">
          <div class="text-xs text-slate-400">
            Ghi chú: Câu hỏi Đúng/Sai trong đề cương có một số ý bị mờ/khuyết đáp án ở bản scan đã được đối chiếu nội dung &amp; gợi ý trả lời trong tài liệu.
          </div>
          <button
            id="btnStartQuiz"
            type="button"
            class="px-6 py-3.5 rounded-xl font-bold text-white bg-gradient-to-r from-indigo-600 via-purple-600 to-fuchsia-600 hover:brightness-110 active:scale-[0.99] shadow-lg transition cursor-pointer"
          >
            Bắt đầu làm bài →
          </button>
        </div>
      </div>
    </section>

    <!-- Màn hình làm bài Quizizz -->
    <section id="quizScreen" class="hidden space-y-5">
      <!-- Thanh tiến độ & điểm -->
      <div class="rounded-2xl bg-slate-900 border border-slate-800 p-4">
        <div class="flex flex-wrap items-center justify-between gap-2 text-xs sm:text-sm mb-2">
          <div class="flex items-center gap-2">
            <span id="qCounter" class="font-bold text-white">Câu 1 / 10</span>
            <span id="qBadge" class="px-2.5 py-0.5 rounded-full text-xs font-semibold bg-indigo-500/20 text-indigo-300"></span>
          </div>
          <div class="flex items-center gap-4">
            <span class="text-emerald-400 font-semibold">Đúng: <strong id="scoreCorrect">0</strong></span>
            <span class="text-indigo-300 font-semibold">Điểm: <strong id="scorePoints">0</strong></span>
          </div>
        </div>
        <div class="w-full h-2.5 rounded-full bg-slate-800 overflow-hidden">
          <div id="progressBar" class="h-full bg-gradient-to-r from-indigo-500 via-purple-500 to-fuchsia-500 transition-all duration-300" style="width: 0%"></div>
        </div>
      </div>

      <!-- Thẻ câu hỏi -->
      <article id="questionCard" class="quiz-card rounded-2xl bg-slate-900 border border-slate-800 p-5 sm:p-7 shadow-xl space-y-5">
        <div id="passageBox" class="hidden p-4 rounded-xl bg-slate-950/80 border-l-4 border-indigo-500 text-sm text-slate-200 leading-relaxed whitespace-pre-line"></div>
        <h2 id="questionStem" class="text-lg sm:text-xl font-bold text-white leading-snug whitespace-pre-line"></h2>

        <!-- Khu vực đáp án Trắc nghiệm -->
        <div id="mcqArea" class="grid grid-cols-1 md:grid-cols-2 gap-3.5"></div>

        <!-- Khu vực đáp án Đúng/Sai (chỉ cần tích các ý Đúng) -->
        <div id="tfArea" class="hidden space-y-3">
          <div class="flex flex-wrap items-center justify-between gap-2 p-3 rounded-xl bg-fuchsia-500/10 border border-fuchsia-400/30 text-xs sm:text-sm text-fuchsia-200">
            <span>Chỉ cần <strong>tích lên các ý ĐÚNG</strong>. Các ý SAI không cần tích.</span>
            <button
              id="btnSubmitTf"
              type="button"
              class="px-4 py-2 rounded-xl font-bold bg-fuchsia-600 hover:bg-fuchsia-500 text-white transition cursor-pointer"
            >
              Chốt đáp án Đúng/Sai
            </button>
          </div>
          <div id="tfItemsList" class="space-y-2.5"></div>
        </div>

        <!-- Phản hồi đúng/sai + giải thích -->
        <div id="feedbackBox" class="hidden rounded-xl p-4 border text-sm space-y-2"></div>

        <!-- Điều hướng dưới câu hỏi -->
        <div class="pt-3 border-t border-slate-800 flex flex-wrap items-center justify-between gap-3">
          <button
            id="btnPrevQ"
            type="button"
            class="px-4 py-2.5 rounded-xl text-sm font-semibold bg-slate-800 hover:bg-slate-700 text-slate-200 disabled:opacity-40 transition cursor-pointer"
          >
            ← Câu trước
          </button>

          <div class="flex items-center gap-2">
            <button
              id="btnSkipOrNext"
              type="button"
              class="px-5 py-2.5 rounded-xl text-sm font-bold bg-indigo-600 hover:bg-indigo-500 text-white transition cursor-pointer"
            >
              Câu tiếp theo →
            </button>
          </div>
        </div>
      </article>
    </section>

    <!-- Màn hình tổng kết -->
    <section id="resultScreen" class="hidden rounded-2xl bg-slate-900 border border-slate-800 p-6 sm:p-8 text-center space-y-5 shadow-xl">
      <div class="inline-flex items-center justify-center w-16 h-16 rounded-2xl bg-gradient-to-br from-emerald-500 to-teal-600 text-3xl font-extrabold text-white mx-auto">
        ✓
      </div>
      <h2 class="text-2xl sm:text-3xl font-extrabold text-white">Hoàn thành lượt ôn tập!</h2>
      <p class="text-slate-300 text-sm sm:text-base">
        Bạn trả lời đúng <strong id="finalCorrect" class="text-emerald-400">0</strong> / <strong id="finalTotal" class="text-white">0</strong> câu • Tổng điểm: <strong id="finalPoints" class="text-indigo-400">0</strong>
      </p>
      <div class="flex flex-wrap items-center justify-center gap-3 pt-2">
        <button id="btnRetry" type="button" class="px-6 py-3 rounded-xl font-bold bg-indigo-600 hover:bg-indigo-500 text-white transition cursor-pointer">
          Làm lại ngay
        </button>
        <button id="btnBackSetup" type="button" class="px-6 py-3 rounded-xl font-semibold bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 transition cursor-pointer">
          Về cài đặt
        </button>
      </div>
    </section>
  </main>

  <script>
    /**
     * DỮ LIỆU CÂU HỎI ĐÃ LỌC ĐÚNG THEO YÊU CẦU:
     * - Trắc nghiệm: Bài 2, Bài 4, Bài 5 (Chủ đề 5), Bài 7 (Chủ đề 3), Bài 8 (Chủ đề 6).
     * - Đúng/Sai: Bài 1, Bài 3, Bài 7 (Chủ đề 3), Bài 8 (Chủ đề 6).
     * - Bỏ tự luận / trả lời ngắn.
     * - Giữ nguyên nội dung câu hỏi & phương án trong đề cương.
     */
    const QUESTION_BANK = [
      // ==================== TRẮC NGHIỆM - BÀI 2 (Cung - Cầu) ====================
      {
        id: 'mcq-b2-1',
        type: 'mcq',
        lesson: 'Bài 2',
        passage: 'Đơn hàng nhiều giúp kim ngạch xuất khẩu 3 nhóm hàng: gạo, rau quả, cà phê liên tục tăng nhanh trong nửa đầu tháng 1-2024. Theo thống kê của Tổng cục Hải quan, nửa đầu tháng 1, cả nước xuất khẩu hơn 194.000 tấn gạo, kim ngạch đạt gần 135 triệu USD, tăng 18% so với cùng kỳ năm 2023. Xuất khẩu cà phê nửa đầu tháng 1 đạt gần 96.000 tấn, với kim ngạch gần 283 triệu USD, so cùng kỳ năm 2023 tăng 4,2% về lượng và tăng mạnh 39,7% về kim ngạch. Rau quả là "anh cả" của tăng trưởng, cụ thể 15 ngày đầu tháng 1 đạt 459 triệu USD. Nếu so với cùng kỳ năm 2023, con số này đang tăng trên 89% và so với tháng liền kề trước đó là trên 12%.',
        stem: 'Câu 1. Trong thông tin trên, một trong những yếu tố ảnh hưởng đến cung là',
        options: ['A. nhu cầu của người mua.', 'B. nguồn gốc của hàng hóa.', 'C. chất lượng của hàng hóa.', 'D. số lượng của hàng hóa đó.'],
        answerIndex: 0
      },
      {
        id: 'mcq-b2-2',
        type: 'mcq',
        lesson: 'Bài 2',
        stem: 'Câu 2. Trên thị trường, khi cầu tăng lên, sản xuất, kinh doanh mở rộng, lượng cung hàng hoá sẽ',
        options: ['A. tăng lên.', 'B. giảm.', 'C. không tăng.', 'D. ổn định.'],
        answerIndex: 0
      },
      {
        id: 'mcq-b2-3',
        type: 'mcq',
        lesson: 'Bài 2',
        stem: 'Câu 3. Trên thị trường khi nhu cầu của người tiêu dùng hàng hóa tăng cao thì người sản xuất sẽ làm theo phương án nào dưới đây?',
        options: ['A. Giữ nguyên quy mô sản xuất.', 'B. Tái cơ cấu sản xuất.', 'C. Mở rộng qui mô sản xuất.', 'D. Thu hẹp sản xuất.'],
        answerIndex: 2
      },
      {
        id: 'mcq-b2-3b',
        type: 'mcq',
        lesson: 'Bài 2',
        passage: 'Trong những tháng đầu năm 2024, giá thanh long có nhiều biến động, nhiều hộ gia đình ở huyện T phá thanh long ruột trắng để trồng thanh long ruột đỏ do có giá cao hơn dao động từ 2000đ-3000đ/1kg.',
        stem: 'Câu 3. Việc chuyển đổi cây trồng thanh long là biểu hiện nào trong nội dung quan hệ cung – cầu?',
        options: ['A. Cung – cầu tác động lẫn nhau.', 'B. Cung – cầu ảnh hưởng đến giá cả thị trường.', 'C. Giá cả ảnh hưởng đến cung – cầu.', 'D. Cung lớn hơn cầu làm cho giá giảm'],
        answerIndex: 2
      },
      {
        id: 'mcq-b2-4',
        type: 'mcq',
        lesson: 'Bài 2',
        stem: 'Câu 4. Người nông dân trồng thanh long ruột đỏ nhiều sẽ dẫn đến điều gì sau đây?',
        options: ['A. Cung tăng.', 'B. Cung giảm.', 'C. Cầu tăng.', 'D. Giá giảm.'],
        answerIndex: 0
      },
      {
        id: 'mcq-b2-5',
        type: 'mcq',
        lesson: 'Bài 2',
        passage: 'Dự báo thời gian tới, thị trường thịt heo sẽ tiếp tục giữ đà tăng do nhu cầu tiêu thụ của thị trường tốt hơn. Nguyên nhân thịt heo hình thành mặt bằng giá mới ở mức cao so với những tháng đầu năm. Theo thương lái và doanh nghiệp sản xuất, kinh doanh sản phẩm chăn nuôi, giá heo hơi tăng trở lại do nguồn cung giảm mạnh khi người chăn nuôi giảm đàn hoặc ngừng nuôi sau nhiều tháng dài gồng mình gánh lỗ.',
        stem: 'Câu 5. Hiện nay trên thị trường giá thịt heo rất cao. Trong trường hợp này cung và giá cả có mối quan hệ như thế nào?',
        options: ['A. Giá cao thì cung giảm.', 'B. Giá cao thì cung tăng.', 'C. Giá thấp thì cung tăng.', 'D. Giá cao thì cầu tăng.'],
        answerIndex: 1
      },
      {
        id: 'mcq-b2-6',
        type: 'mcq',
        lesson: 'Bài 2',
        stem: 'Câu 6. Giá thịt heo ngày càng tăng cao thì thị trường sẽ có những biến động như thế nào?',
        options: ['A. Cầu giảm.', 'B. Cầu tăng.', 'C. Cung giảm.', 'D. Giá giảm.'],
        answerIndex: 0
      },
      {
        id: 'mcq-b2-7',
        type: 'mcq',
        lesson: 'Bài 2',
        passage: 'Tháng 5 mùa vải thiều vào đầu vụ thu hoạch. Giá cao vải năm nay cao hơn so với đầu vụ năm ngoái 5.000₫ -7.000đ/1kg. Chị K rất thích ăn vải thiều, nhưng giá lại quá cao vì nguồn cung thị trường thấp nên chị đã chuyển sang dùng các loại trái cây khác có giá cả phù hợp.',
        stem: 'Câu 7. Chị K đã vận dụng tốt quy luật nào sau đây?',
        options: ['A. Cạnh tranh.', 'B. Cung - cầu.', 'C. Giá trị.', 'D. Tiêu dùng.'],
        answerIndex: 1
      },
      {
        id: 'mcq-b2-8',
        type: 'mcq',
        lesson: 'Bài 2',
        stem: 'Câu 8. Việc chị K chuyển sang lựa chọn mua những loại trái cây khác là nội dung nào của quy luật cung – cầu?',
        options: ['A. Khái niệm.', 'B. Nguyên nhân.', 'C. Mối quan hệ.', 'D. Vai trò.'],
        answerIndex: 3
      },
      {
        id: 'mcq-b2-9',
        type: 'mcq',
        lesson: 'Bài 2',
        passage: 'Nếp cái hoa vàng hay còn gọi là nếp bắc là loại lúa nếp được cấy trồng vào vụ mùa (khoảng từ tháng 5 đến tháng 10 âm lịch) ở các tỉnh trung du, đồng bằng Bắc Bộ và khi trổ bông thì phấn hoa có màu vàng (chứ không phải là màu trắng như các giống lúa thông thường). Đây là loại nếp có hạt tròn to, vị ngọt nhẹ, cơm dẻo, mềm, thơm tự nhiên và có thành phần dinh dưỡng khá cao: Protein: Chiếm 71.6 %, canxi 32 mg (3%), sắt 0.80 mg (6%), magiê 28 mg (7%). Vì thế nên nếp cái hoa vàng thường được sử dụng để gói bánh chưng ngày Tết. Gần đến Tết nguyên đán, nhu cầu mua gạo nếp ăn Tết tăng cao khiến nguồn cung không đủ, giá cả cũng sôi động hơn trên thị trường. Giá gạo nếp trên thị trường dao động từ 30.000 đến 50.000 đồng/kg.',
        stem: 'Câu 9. Trong những nhân tố dưới đây, nhân tố nào ảnh hưởng nhiều nhất đến cầu về dịch vụ, hàng hoá trong trường hợp trên?',
        options: ['A. Thu nhập của người tiêu dùng.', 'B. Dự đoán của người tiêu dùng về thị trường.', 'C. Tâm lí, tập quán hoặc thị hiếu của người tiêu dùng.', 'D. Đặc điểm của gạo nếp cái hoa vàng.'],
        answerIndex: 2
      },
      {
        id: 'mcq-b2-10',
        type: 'mcq',
        lesson: 'Bài 2',
        stem: 'Câu 10. Trong trường hợp trên vào dịp gần Tết, cung, cầu sẽ có biểu hiện như thế nào?',
        options: ['A. Cung lớn hơn cầu.', 'B. Cung nhỏ hơn cầu.', 'C. Cung bằng Cầu.', 'D. Cung, cầu tác động lẫn nhau.'],
        answerIndex: 1
      },
      {
        id: 'mcq-b2-11',
        type: 'mcq',
        lesson: 'Bài 2',
        stem: 'Câu 11. Trong nền kinh tế thị trường, vai trò của quan hệ cung cầu đối với chủ thể tiêu dùng là gì?',
        options: ['A. Là căn cứ để lựa chọn việc mua hàng hóa phù hợp.', 'B. Là cơ sở để đưa ra các biện pháp, chính sách cân đối cung cầu.', 'C. Là tác nhân trực tiếp khiến giá cả thường xuyên biến động.', 'D. Là cơ sở để đưa ra các biện pháp, chính sách bình ổn thị trường.'],
        answerIndex: 0
      },
      {
        id: 'mcq-b2-12',
        type: 'mcq',
        lesson: 'Bài 2',
        passage: 'Thịt lợn là món ăn ưa thích của nhiều người. Do thu nhập còn hạn chế nên vào thời điểm giá thịt lợn quá cao, chị N chuyển sang các loại sản phẩm khác thay thế có giá cả ổn định hơn như: cá, thịt, gà, trứng,...',
        stem: 'Câu 12. Chị N chuyển sang mua các loại hàng hóa khác là nội dung nào sau đây của quy luật cung – cầu?',
        options: ['A. Khái niệm.', 'B. Đặc điểm.', 'C. Tính chất.', 'D. Vai trò.'],
        answerIndex: 3
      },
      {
        id: 'mcq-b2-13',
        type: 'mcq',
        lesson: 'Bài 2',
        stem: 'Câu 13. Trên thị trường, giá thịt lợn tăng cao sẽ dẫn đến hiện tượng nào sau đây?',
        options: ['A. Cầu giảm.', 'B. Cung giảm.', 'C. Cầu tăng.', 'D. Giá giảm.'],
        answerIndex: 0
      },
      {
        id: 'mcq-b2-14',
        type: 'mcq',
        lesson: 'Bài 2',
        passage: 'Theo ghi nhận của phóng viên Dân Việt tại một số hệ thống siêu thị điện máy lớn như Mediamart, Điện Máy xanh, Pico... từ cuối tháng 3, nhu cầu mua sắm điều hòa của người dân tăng cao, không khí ngày càng nắng làm cho người dân đổ xô nhau đi mua máy điều hòa.',
        stem: 'Câu 14. Khi nhu cầu mua máy điều hòa tăng thì lượng cung máy điều hòa biến động như thế nào?',
        options: ['A. Tăng.', 'B. Giảm', 'C. Không tăng.', 'D. Không giảm.'],
        answerIndex: 0
      },
      {
        id: 'mcq-b2-15',
        type: 'mcq',
        lesson: 'Bài 2',
        stem: 'Câu 15. Số lượng người mua máy điều hòa ngày càng nhiều giá cả sẽ biến động như thế nào?',
        options: ['A. Tăng.', 'B. Giảm.', 'C. Không tăng.', 'D. Không giảm'],
        answerIndex: 0
      },
      {
        id: 'mcq-b2-16',
        type: 'mcq',
        lesson: 'Bài 2',
        passage: 'Cô D rất thích một cái túi da hàng hiệu của công ty k nhưng chưa đủ tiền để mua vì giá quá cao. Hiện tại do yêu cầu công việc cô rất cần có một cái túi đựng máy tính và các tài liệu.',
        stem: 'Câu 16. Cô D nên sử dụng giải pháp nào sau đây để phù hợp với quy luật cung - cầu?',
        options: ['A. Không cần dùng túi xách nữa.', 'B. Mua tạm một cái túi bình thường để dùng.', 'C. Mặc bất tiện, cứ đợi đủ tiền mới mua cái túi xách hàng hiệu kia.', 'D. Vay ngân hàng lấy tiền mua túi xách.'],
        answerIndex: 1
      },
      {
        id: 'mcq-b2-17',
        type: 'mcq',
        lesson: 'Bài 2',
        stem: 'Câu 17. Cô D nên mua loại túi khác phù hợp với khả năng tài chính của mình là vận dụng nội dung nào của quy luật cung- cầu?',
        options: ['A. Khái niệm.', 'B. Đặc điểm.', 'C. Tính chất.', 'D. Vai trò.'],
        answerIndex: 3
      },
      {
        id: 'mcq-b2-18',
        type: 'mcq',
        lesson: 'Bài 2',
        passage: 'Trong 3 tháng tới, anh G là giám đốc một cơ sở sản xuất mặt hàng áo khoác ra quyết định cắt giảm lượng áo khoác đưa ra thị trường tại các tỉnh miền Trung vì các tỉnh này đang vào hè thời tiết nắng nóng nên sức tiêu thụ giảm.',
        stem: 'Câu 18. Anh G đã vận dụng nội dung quan hệ cung – cầu nào sau đây?',
        options: ['A. Cầu giảm xuống, cung tăng lên.', 'B. Cầu giảm xuống, cung giảm theo.', 'C. Cầu tăng lên, cung tăng lên.', 'D. Cầu tăng lên, cung giảm xuống.'],
        answerIndex: 1
      },
      {
        id: 'mcq-b2-19',
        type: 'mcq',
        lesson: 'Bài 2',
        stem: 'Câu 19. Anh G cắt giảm lượng áo khoác đưa ra thị trường tại các tỉnh miền Trung là vận dụng nội dung nào của quy luật cung- cầu?',
        options: ['A. Khái niệm.', 'B. Đặc điểm.', 'C. Tính chất.', 'D. Vai trò.'],
        answerIndex: 3
      },
      {
        id: 'mcq-b2-19b',
        type: 'mcq',
        lesson: 'Bài 2',
        passage: 'Trong những ngày gần đây, giá trứng gà tăng liên tục do nhu cầu người dân tăng. Cụ thể, tại TP. HCM, giá trứng gà hiện tại ở ngưỡng 40-45 nghìn đồng một chục, tăng khoảng 10-15 nghìn đồng (khoảng 30-50%) so với cuối năm ngoái. Riêng trứng gà công nghiệp tăng gần gấp đôi, lên ngưỡng 35-40 nghìn đồng một chục.',
        stem: 'Câu 19. Trên thị trường, khi giá trứng gà tăng thì xảy ra trường hợp nào sau đây?',
        options: ['A. Cầu tăng.', 'B. Cung và cầu giảm.', 'C. Cung tăng.', 'D. Cung giảm, cầu tăng.'],
        answerIndex: 2
      },
      {
        id: 'mcq-b2-10b',
        type: 'mcq',
        lesson: 'Bài 2',
        stem: 'Câu 10. Trên thị trường, khi giá trứng gà tăng thì xảy ra trường hợp nào sau đây?',
        options: ['A. cầu giảm.', 'B. Cung và cầu giảm.', 'C. Cung giảm.', 'D. Cung tăng, cầu tăng.'],
        answerIndex: 0
      },
      // Lưu ý: Trong PDF Bài 2 phần Trắc nghiệm đánh số bị lặp ở Câu 3 (đoạn thanh long) và Câu 19/10 (đoạn trứng gà), nên tổng thực tế là 22 mục (20 số thứ tự gốc).

      // ==================== TRẮC NGHIỆM - BÀI 4 (Thất nghiệp) ====================
      {
        id: 'mcq-b4-1',
        type: 'mcq',
        lesson: 'Bài 4',
        passage: 'Kinh tế Việt Nam khởi sắc, tăng trưởng kinh tế đạt 7,08% so với 2017- mức tăng cao nhất trong 11 năm qua. Chất lượng tăng trưởng và đầu tư kinh doanh được cải thiện, doanh nghiệp thành lập mới tăng mạnh. Nền tảng kinh tế vĩ mô từng bước được củng cố và tăng cường, tỷ lệ thất nghiệp và thiếu việc làm có xu hướng giảm dần. Tỷ lệ thất nghiệp còn 2,19%. Từ năm 2020 đến 2021, do dịch Covid 19 ảnh hưởng nghiêm trọng đến mọi nền kinh tế, đặc biệt là trong quý 3 năm 2021 nhiều địa phương có vai trò trọng điểm về kinh tế phải thực hiện giãn cách xã hội kéo dài để phòng chống dịch bệnh, tỷ lệ thất nghiệp năm 2021 lên đến 3,2%, khiến cho tổng sản phẩm trong nước (GDP) năm 2021 giảm so với năm 2020.',
        stem: 'Câu 1: Thất nghiệp đã tác động đến nền kinh tế thế nào?',
        options: ['A. Trật tự xã hội không ổn định.', 'B. Tốc độ tăng trưởng kinh tế giảm.', 'C. Hiện tượng bãi công tăng lên.', 'D. Phát sinh nhiều tệ nạn xã hội; trật tự, an ninh xã hội không ổn định.'],
        answerIndex: 1
      },
      {
        id: 'mcq-b4-2',
        type: 'mcq',
        lesson: 'Bài 4',
        stem: 'Câu 2: Loại hình thất nghiệp gắn liền với sự biến động cơ cấu kinh tế và sự thay đổi của công nghệ dẫn đến yêu cầu lao động có trình độ cao hơn, lao động không đáp ứng yêu cầu sẽ bị đào thải là hình thức',
        options: ['A. thất nghiệp cơ cấu.', 'B. thất nghiệp tạm thời.', 'C. thất nghiệp tự nguyện.', 'D. thất nghiệp chu kỳ.'],
        answerIndex: 0
      },
      {
        id: 'mcq-b4-3',
        type: 'mcq',
        lesson: 'Bài 4',
        stem: 'Câu 3: Để tìm được việc làm phù hợp với bản thân, học sinh cần trang bị cho mình những gì?',
        options: ['A. Kiến thức chuyên ngành về kinh tế.', 'B. Chỉ ưu tiên học về các chuyên ngành của mình.', 'C. Không quan tâm đến xu thế của thị trường việc làm.', 'D. Kiến thức cơ bản về nghề nghiệp, trau dồi kĩ năng, nắm được xu thế của thị trường việc làm.'],
        answerIndex: 3
      },
      {
        id: 'mcq-b4-4',
        type: 'mcq',
        lesson: 'Bài 4',
        stem: 'Câu 4: Về mặt xã hội, khi thất nghiệp tăng cao sẽ gián tiếp dẫn đến phát sinh nhiều',
        options: ['A. công ty mới thành lập.', 'B. tệ nạn xã hội tiêu cực.', 'C. hiện tượng xã hội tốt.', 'D. nhiều người thu nhập cao.'],
        answerIndex: 1
      },
      {
        id: 'mcq-b4-5',
        type: 'mcq',
        lesson: 'Bài 4',
        passage: 'Do tác động của khủng hoảng kinh tế, công ty Z lên kế hoạch tinh giảm và tinh giảm một số bộ phận. Chị H sau khi viết đơn xin nghỉ việc và được nhận trợ cấp, chị đã dùng số tiền đó để mở một cửa hàng tạp hóa công việc dần đi vào ổn định. Chị M sau khi nghỉ việc đã nộp đơn lên cơ quan chức năng và được hưởng trợ cấp thất nghiệp theo quy định. Anh L, vốn là thợ có tay nghề cao sau khi nghỉ việc đã nộp đơn vào công ty P, trong lúc chờ ký hợp đồng anh tranh thủ đi du lịch cùng gia đình kết hợp tìm kiếm cơ hội kinh doanh. Chị Q sau khi nghỉ việc tại công ty X đã được công ty T nhận vào làm việc và trải qua thời gian tập sự 3 tháng trước khi ký hợp đồng chính thức.',
        stem: 'Câu 5. Những ai dưới đây đang ở trong tình trạng thất nghiệp?',
        options: ['A. Chị H và chị M.', 'B. Anh L và chị Q.', 'C. Chị M và anh L.', 'D. Chị Q và chị H.'],
        answerIndex: 2
      },
      {
        id: 'mcq-b4-6',
        type: 'mcq',
        lesson: 'Bài 4',
        stem: 'Câu 6. Nguyên nhân dẫn đến thất nghiệp của chị H và chị M là',
        options: ['A. Bị đuổi việc do vi phạm kỷ luật.', 'B. Do thiếu kỹ năng làm việc.', 'C. Do không hài lòng với công việc hiện tại.', 'D. Do cơ sở kinh doanh cắt giảm nhân sự.'],
        answerIndex: 3
      },
      {
        id: 'mcq-b4-7',
        type: 'mcq',
        lesson: 'Bài 4',
        passage: 'Theo thống kê của Sở Y tế tỉnh N, số sinh viên theo học các ngành Dược, Điều dưỡng ở các hệ cao đẳng, trung cấp tốt nghiệp hằng năm rất lớn. Tuy nhiên mỗi năm, tỉnh chỉ bố trí được chỗ làm với số lượng có hạn cho đối tượng này nên nhiều sinh viên ra trường bị thất nghiệp. Trong khi đó, tỉnh rất cần các bác sĩ có chuyên môn cao nhưng lại khó tuyển dụng.',
        stem: 'Câu 7. Nguyên nhân dẫn đến tình trạng thất nghiệp trong trường hợp trên là do yếu tố nào dưới đây?',
        options: ['A. Do không hài lòng với công việc.', 'B. Do vi phạm kỷ luật lao động.', 'C. Do cơ sở kinh doanh đóng cửa.', 'D. Do mất cân đối cung cầu lao động.'],
        answerIndex: 3
      },
      {
        id: 'mcq-b4-8',
        type: 'mcq',
        lesson: 'Bài 4',
        stem: 'Câu 8. Nguyên nhân Sở Y tế tỉnh N thiếu bác sĩ có chuyên môn cao là',
        options: ['A. do điều kiện làm việc của Sở kém.', 'B. Do sinh viên theo học Đại học chưa nhiều.', 'C. Do sinh viên muốn làm việc tại các thành phố lớn.', 'D. Do chưa có các chế độ đãi ngộ tốt.'],
        answerIndex: 3
      },
      {
        id: 'mcq-b4-9',
        type: 'mcq',
        lesson: 'Bài 4',
        passage: 'Trên địa bàn huyện X, gia đình anh H và vợ là chị D, do kinh tế khó khăn, anh H quyết định đưa cả gia đình về quê sinh sống. Sau khi tìm hiểu một số công ty, anh H quyết định nộp hồ sơ xin việc vào một số công ty trên địa bàn. Chị D vốn là giáo viên mầm non, sau khi chuyển về quê, chị xin vào làm tạp vụ tại một cơ sở sản xuất kinh doanh với mức lương thấp nên chị chưa muốn đi làm. Bố anh là ông K năm nay 55 tuổi, đã làm cho một công ty sản xuất ôtô gần 30 năm. Vì có trình độ tay nghề cao nên khi doanh nghiệp tái cơ cấu, ông K tiếp tục làm việc đến khi về hưu. Em trai anh H là anh Y là kỹ sư công nghệ thông tin cho một công ty có vốn nước ngoài.',
        stem: 'Câu 9. Những ai dưới đây đang ở trong tình trạng thất nghiệp?',
        options: ['A. Anh H, chị D.', 'B. Ông K, chị H.', 'C. anh Y, chị H, ông D', 'D. Chị D, ông K, anh H.'],
        answerIndex: 0
      },
      {
        id: 'mcq-b4-10',
        type: 'mcq',
        lesson: 'Bài 4',
        stem: 'Câu 10. Tình trạng thất nghiệp của chị D được gọi là thất nghiệp',
        options: ['A. tự nguyện.', 'B. cơ cấu.', 'C. tạm thời.', 'D. chu kỳ.'],
        answerIndex: 0
      },

      // ==================== TRẮC NGHIỆM - BÀI 5 (Đạo đức kinh doanh - Chủ đề 3) ====================
      {
        id: 'mcq-b5-1',
        type: 'mcq',
        lesson: 'Bài 5 (CĐ3)',
        passage: 'Ngày 19.5 Liên đoàn Thương mại và Công nghiệp Việt Nam (VCCI) chính thức công bố 6 Quy tắc đạo đức doanh nhân Việt Nam và phát động thực hiện trong cộng đồng doanh nhân toàn quốc. Cụ thể, Quy tắc đạo đức doanh nhân Việt Nam, bao gồm 6 điều vừa được VCCI công bố bao gồm: Tạo giá trị kinh tế cho xã hội; Tuân thủ pháp luật; Minh bạch, công bằng, liêm chính; Sáng tạo, hợp tác, cùng phát triển; Tôn trọng thiên nhiên, bảo vệ môi trường; Yêu nước, có trách nhiệm với xã hội và gia đình.',
        stem: 'Câu 1: Đạo đức kinh doanh là',
        options: [
          'A. tập hợp một số nguyên tắc, chuẩn mực đạo đức cơ bản được biểu hiện cụ thể trong các lĩnh vực kinh doanh.',
          'B. tập hợp các nguyên tắc, chuẩn mực đạo đức cơ bản được biểu hiện cụ thể trong các lĩnh vực kinh doanh.',
          'C. một trong các yếu tố mà bắt buộc các ai làm việc trong lĩnh vực kinh doanh đều phải thực hiện theo.',
          'D. các yếu tố cần bắt buộc phải học trước khi muốn tham gia vào thị trường kinh doanh.'
        ],
        answerIndex: 1
      },
      {
        id: 'mcq-b5-2',
        type: 'mcq',
        lesson: 'Bài 5 (CĐ3)',
        stem: 'Câu 2: Các quy tắc trong kinh doanh được đề cập trong thông tin trên thể hiện nội dung nào của đạo đức kinh doanh?',
        options: [
          'A. Vai trò của đạo đức trong kinh doanh.',
          'B. Biểu hiện của đạo đức kinh doanh.',
          'C. Trách nhiệm của chủ doanh nghiệp trong kinh doanh.',
          'D. Trách nhiệm của những người tham gia phân phối hàng hóa trong kinh doanh.'
        ],
        answerIndex: 1
      },
      {
        id: 'mcq-b5-3',
        type: 'mcq',
        lesson: 'Bài 5 (CĐ3)',
        stem: 'Câu 3: Một trong những biểu hiện của việc thực hiện tốt đạo đức kinh doanh là các chủ thể kinh tế khi tiến hành kinh doanh đều chú trọng việc',
        options: ['A. bảo vệ môi trường.', 'B. đầu tư quảng cáo trực tuyến.', 'C. đào tạo chuyên gia.', 'D. ứng dụng công nghệ số hóa.'],
        answerIndex: 0
      },
      {
        id: 'mcq-b5-4',
        type: 'mcq',
        lesson: 'Bài 5 (CĐ3)',
        stem: 'Câu 4: Đạo đức kinh doanh thể hiện ở nguyên tắc nào dưới đây?',
        options: ['A. Tôn trọng bản thân mình.', 'B. Tôn trọng con người.', 'C. Tôn trọng lợi ích nhóm.', 'D. Tôn trọng lợi ích của bản thân'],
        answerIndex: 1
      },
      {
        id: 'mcq-b5-5',
        type: 'mcq',
        lesson: 'Bài 5 (CĐ3)',
        passage: 'Trong những năm gần đây, các doanh nghiệp lớn ở Việt Nam luôn được các tổ chức định giá thương hiệu đánh giá rất cao. Ví dụ năm 2023, Brand Finance... với chủ đề "Phát triển xanh - Cách tiếp cận phù hợp cho các thương hiệu Việt"... Điểm chung của các thương hiệu này là việc các tổ chức tín dụng không chỉ căn cứ vào kết quả hoạt động sản xuất kinh doanh của doanh nghiệp mà còn đánh giá các hoạt động thể hiện Đạo đức của doanh nghiệp thông qua trách nhiệm xã hội (CSR), sự gắn kết của nhân viên, đối tác...',
        stem: 'Câu 5: Các chủ thể kinh tế cần phải có đạo đức kinh doanh vì',
        options: [
          'A. đạo đức kinh doanh sẽ sinh ra nhiều lợi ích cho xã hội.',
          'B. đảm bảo cho sự tồn tại, thành công phát triển của doanh nghiệp và mang lại ích lợi cho người tiêu dùng.',
          'C. đạo đức trong kinh doanh mang lại các lợi ích cho người tiêu dùng.',
          'D. mang lại các lợi ích trước mắt cho doanh nghiệp.'
        ],
        answerIndex: 1
      },
      {
        id: 'mcq-b5-6',
        type: 'mcq',
        lesson: 'Bài 5 (CĐ3)',
        stem: 'Câu 6. Đối với chủ thể sản xuất, kinh doanh, đạo đức kinh doanh biểu hiện tập trung nhất ở đức tính nào dưới đây?',
        options: ['A. Tính thật thà.', 'B. Tính trung thực.', 'C. Tính quyết đoán.', 'D. Tính kiên trì.'],
        answerIndex: 1
      },
      {
        id: 'mcq-b5-7',
        type: 'mcq',
        lesson: 'Bài 5 (CĐ3)',
        stem: 'Câu 7: Đối với các chủ thể sản xuất kinh doanh, việc hoàn thành tốt các nhiệm vụ đề ra, đem được lại lợi ích đồng thời cho doanh nghiệp và xã hội là đã thực hiện tốt phẩm chất đạo đức kinh doanh nào dưới đây?',
        options: ['A. Trung thực', 'B. Trách nhiệm', 'C. Có nguyên tắc', 'D. Gắn kết các lợi ích.'],
        answerIndex: 1
      },
      {
        id: 'mcq-b5-8',
        type: 'mcq',
        lesson: 'Bài 5 (CĐ3)',
        stem: 'Câu 8. Doanh nghiệp nào đã thực hiện chưa tốt phương châm Thương hiệu xanh?',
        options: ['A. Công ty Cổ phần FPT.', 'B. Tập đoàn Viễn thông quân đội Viettel.', 'C. Công ty Cổ phần sữa Việt Nam Vinamilk.', 'D. Formosa Hà Tĩnh.'],
        answerIndex: 3
      },
      {
        id: 'mcq-b5-9',
        type: 'mcq',
        lesson: 'Bài 5 (CĐ3)',
        passage: 'Đặt mục tiêu vì lợi nhuận nên nhiều doanh nhân đã bất chấp pháp luật, đã xem nhẹ trách nhiệm của mình đối với xã hội, với người lao động, với nhà đầu tư như vi phạm quyền sở hữu trí tuệ, tàn phá môi trường, gian lận, lừa đảo, chiếm đoạt tài sản...',
        stem: 'Câu 9. Đối với Nhà nước và xã hội, đạo đức kinh doanh của chủ thể sản xuất kinh doanh không biểu hiện ở hành vi, việc làm nào dưới đây?',
        options: ['A. Tuân thủ quy định của pháp luật.', 'B. Nộp thuế đầy đủ và đúng hạn.', 'C. Không sản xuất hàng quốc cấm.', 'D. Sử dụng các thủ đoạn phi pháp.'],
        answerIndex: 3
      },
      {
        id: 'mcq-b5-10',
        type: 'mcq',
        lesson: 'Bài 5 (CĐ3)',
        stem: 'Câu 10: Trong thông tin trên, các chủ thể kinh doanh đã không thực hiện đúng biểu hiện đạo đức kinh doanh nào?',
        options: [
          'A. Mục tiêu lợi nhuận của doanh nghiệp.',
          'B. Bảo đảm an ninh trật tự.',
          'C. Bảo vệ quyền lợi người tiêu dùng.',
          'D. Nộp thuế đầy đủ và đúng hạn.'
        ],
        answerIndex: 2
      },
      {
        id: 'mcq-b5-11',
        type: 'mcq',
        lesson: 'Bài 5 (CĐ3)',
        passage: 'Đặt mục tiêu vì lợi nhuận nên nhiều doanh nhân đã bất chấp pháp luật, đã xem nhẹ trách nhiệm của mình đối với xã hội, với người lao động, với nhà đầu tư như vi phạm quyền sở hữu trí tuệ, tàn phá môi trường, gian lận, lừa đảo, chiếm đoạt tài sản... Người dân đôi khi chưa thực sự tin tưởng với hàng Việt Nam khi thực phẩm được dán mác “sản phẩm sạch” đã nhiễm chỉ vì “ngậm” thuốc trừ sâu trầm trọng, nhiều hoa quả được bày bán bị phơi nắng trong một thời gian dài mà vẫn tươi ngon, thậm chí, một số thương hiệu lớn cũng bị phát hiện gian lận xuất xứ hàng hóa.',
        stem: 'Câu 11. Biểu hiện đạo đức nào trong kinh doanh không được các chủ thể trong thông tin thực hiện đúng?',
        options: ['A. Thực hiện cam kết với khách hàng.', 'B. Bảo đảm an ninh trật tự.', 'C. Sản xuất kinh doanh hàng kém chất lượng.', 'D. Thực hiện nghĩa vụ nộp thuế.'],
        answerIndex: 2
      },
      {
        id: 'mcq-b5-10b',
        type: 'mcq',
        lesson: 'Bài 5 (CĐ3)',
        passage: 'Là một nhà kinh doanh có kinh nghiệm lâu năm trong việc kinh doanh đồ gỗ, mỹ nghệ, anh C rất hứng thú với hình thức kinh doanh mới kinh doanh online thông qua các kênh như Facebook, Zalo, Tiktok, Youtoube. Để hiểu rõ hơn về loại hình kinh doanh này, anh C đã dành 3 tháng để đăng ký khoá học Kinh doanh online ở Hà Nội, đồng thời anh C chủ động tự tìm hiểu nội dung các loại Luật, nghị định, thông tư về kinh doanh online, đăng ký thành lập Công ty TNHH CK. Anh C cùng với vợ là chị K và con trai là T, thuê thêm một nhân viên kế toán, mười tám thợ sản xuất và giúp việc, công ty làm ăn phát đạt, lợi nhuận sau thuế gần hai chục tỷ đồng trong năm đầu tiên. Để tạo lợi thế trong cạnh tranh đến từ các công ty khác, anh C đã lên kế hoạch sản xuất các sản phẩm thân thiện với môi trường, vừa chất lượng, giá cả phải chăng, vừa phù hợp với tâm lý tiêu dùng người Việt.',
        stem: 'Câu 10. Công ty TNHH CK hoạt động trong lĩnh vực nào?',
        options: ['A. Kinh doanh online', 'B. Kinh doanh đồ gỗ, mỹ nghệ.', 'C. Kinh doanh trên nền tảng công nghệ.', 'D. Kinh doanh lĩnh vực tư vấn Luật.'],
        answerIndex: 1
      },
      {
        id: 'mcq-b5-11b',
        type: 'mcq',
        lesson: 'Bài 5 (CĐ3)',
        passage: 'Là một nhà kinh doanh có kinh nghiệm lâu năm trong việc kinh doanh đồ gỗ, mỹ nghệ, anh C rất hứng thú với hình thức kinh doanh mới kinh doanh online thông qua các kênh như Facebook, Zalo, Tiktok, Youtoube. Để tạo lợi thế trong cạnh tranh đến từ các công ty khác, anh C đã lên kế hoạch sản xuất các sản phẩm thân thiện với môi trường, vừa chất lượng, giá cả phải chăng, vừa phù hợp với tâm lý tiêu dùng người Việt.',
        stem: 'Câu 11. Anh C đã không sử dụng những biện pháp xây dựng văn hóa tiêu dùng nào?',
        options: ['A. Chủ động xây dựng chiến lược kinh doanh.', 'B. Đón đầu nhu cầu, thị hiếu của người tiêu dùng.', 'C. Hướng tới sản xuất những sản phẩm thân thiện với môi trường.', 'D. Hướng tới mục tiêu lợi nhuận bỏ qua yếu tố môi trường.'],
        answerIndex: 3
      },
      {
        id: 'mcq-b5-12b',
        type: 'mcq',
        lesson: 'Bài 5 (CĐ3)',
        passage: 'Là một nhà kinh doanh có kinh nghiệm lâu năm trong việc kinh doanh đồ gỗ, mỹ nghệ, anh C rất hứng thú với hình thức kinh doanh mới kinh doanh online thông qua các kênh như Facebook, Zalo, Tiktok, Youtoube. Để tạo lợi thế trong cạnh tranh đến từ các công ty khác, anh C đã lên kế hoạch sản xuất các sản phẩm thân thiện với môi trường, vừa chất lượng, giá cả phải chăng, vừa phù hợp với tâm lý tiêu dùng người Việt.',
        stem: 'Câu 12. Trong tình huống trên, biện pháp xây dựng văn hóa tiêu dùng nào chưa được thực hiện trong?',
        options: [
          'A. Doanh nghiệp chủ động chiến lược sản xuất kinh doanh.',
          'B. Nhà nước cần có chủ trương chính sách kinh tế phù hợp.',
          'C. Doanh nghiệp đón đầu nhu cầu, thị hiếu tiêu dùng mới.',
          'D. Nhân dân thay đổi nhận thức và hành động vì cộng đồng.'
        ],
        answerIndex: 1
      },

      // ==================== TRẮC NGHIỆM - BÀI 7 (Chủ đề 5) ====================
      {
        id: 'mcq-b7-1',
        type: 'mcq',
        lesson: 'Bài 7 (CĐ5)',
        passage: 'Trong phiên giao dịch giới thiệu việc làm được tổ chức tại tỉnh M, có 28 cơ sở sản xuất, kinh doanh tham gia. Số lượng lao động cần tuyển dụng gần 1.000 người với mức lương, điều kiện làm việc, chế độ ưu đãi,... và các thoả thuận khác. Vị trí việc làm cần tuyển dụng gồm: nhân viên giao hàng, công nhân kĩ thuật, công nhân sản xuất, kế toán, nhân viên kinh doanh, nhân viên tư vấn,... Có hơn 1.200 người lao động đã đến đây tìm việc làm. Sau khi thoả thuận, các cơ sở sản xuất, kinh doanh với vai trò là người sử dụng lao động đã kí kết, xác lập hợp đồng lao động với những người lao động ứng tuyển đủ điều kiện và sẵn sàng làm việc.',
        stem: 'Câu 1. Hoạt động được tổ chức tại tỉnh M với sự tham gia của 28 cơ sở sản xuất, kinh doanh và hơn 1.200 người lao động đến tìm việc làm là thị trường',
        options: ['A. lao động.', 'B. việc làm.', 'C. chứng khoán.', 'D. tiền tệ.'],
        answerIndex: 0
      },
      {
        id: 'mcq-b7-2',
        type: 'mcq',
        lesson: 'Bài 7 (CĐ5)',
        stem: 'Câu 2. Việc người sử dụng lao động và người lao động thoả thuận về mức lương, điều kiện làm việc, chế độ ưu đãi,... và các thoả thuận khác đã được ký kết, xác lập hợp đồng lao động là',
        options: ['A. lao động.', 'B. việc làm.', 'C. giao kết.', 'D. hợp tác.'],
        answerIndex: 1
      },
      {
        id: 'mcq-b7-3',
        type: 'mcq',
        lesson: 'Bài 7 (CĐ5)',
        passage: 'Trong phiên giao dịch giới thiệu việc làm được tổ chức tại tỉnh M, có 28 cơ sở sản xuất, kinh doanh tham gia. Số lượng lao động cần tuyển dụng gần 1.000 người với mức lương, điều kiện làm việc, chế độ ưu đãi,... và các thoả thuận khác. Vị trí việc làm cần tuyển dụng gồm: nhân viên giao hàng, công nhân kĩ thuật, công nhân sản xuất, kế toán, nhân viên kinh doanh, nhân viên tư vấn,... Có hơn 1.200 người lao động đã đến đây tìm việc làm. Sau khi thoả thuận, các cơ sở sản xuất, kinh doanh với vai trò là người sử dụng lao động đã kí kết, xác lập hợp đồng lao động với những người lao động ứng tuyển đủ điều kiện và sẵn sàng làm việc.',
        stem: 'Câu 3. Phiên giao dịch việc làm đã giúp cho các cơ sở sản xuất, kinh doanh tuyển dụng được lao động và những người lao động đã tìm được việc làm phù hợp là biểu hiện nội dung nào sau đây?',
        options: [
          'A. Mối quan hệ giữa thị trường lao động và thị trường việc làm.',
          'B. Mối quan hệ giữa những người sử dụng lao động với nhau.',
          'C. Mối quan hệ giữa lao động và thị trường lao động.',
          'D. Mối quan hệ giữa việc làm và thị trường việc làm.'
        ],
        answerIndex: 0
      },
      {
        id: 'mcq-b7-4',
        type: 'mcq',
        lesson: 'Bài 7 (CĐ5)',
        passage: 'Sau khi tốt nghiệp Trường Đại học Xây dựng B, anh T được tuyển dụng vào làm việc tại một công ty xây dựng với mức lương 15 triệu đồng/tháng. Để có thêm thu nhập cho gia đình và trang trải cuộc sống, vợ anh cũng tham gia hoạt động lao động, chị mở một cửa hàng bán quần áo, lợi nhuận trung bình 10 triệu đồng/tháng. Khoản thu nhập hợp pháp từ tiền lương và cửa hàng đã giúp gia đình anh T có cuộc sống ổn định.',
        stem: 'Câu 4. Việc anh T được tuyển dụng vào làm việc tại một công ty xây dựng với mức lương 15 triệu đồng/tháng được gọi là',
        options: ['A. lao động.', 'B. việc làm.', 'C. giao tiếp.', 'D. kết hợp.'],
        answerIndex: 1
      },
      {
        id: 'mcq-b7-5',
        type: 'mcq',
        lesson: 'Bài 7 (CĐ5)',
        passage: 'Sau khi tốt nghiệp Trường Đại học Xây dựng B, anh T được tuyển dụng vào làm việc tại một công ty xây dựng với mức lương 15 triệu đồng/tháng. Để có thêm thu nhập cho gia đình và trang trải cuộc sống, vợ anh cũng tham gia hoạt động lao động, chị mở một cửa hàng bán quần áo, lợi nhuận trung bình 10 triệu đồng/tháng. Khoản thu nhập hợp pháp từ tiền lương và cửa hàng đã giúp gia đình anh T có cuộc sống ổn định.',
        stem: 'Câu 5. Vợ anh T mở cửa hàng bán quần áo mang lại lợi nhuận trung bình 10 triệu đồng/tháng được gọi là gì?',
        options: ['A. Lao động.', 'B. Việc làm.', 'C. Công ty.', 'D. Tập đoàn.'],
        answerIndex: 1
      },
      {
        id: 'mcq-b7-6',
        type: 'mcq',
        lesson: 'Bài 7 (CĐ5)',
        passage: 'Tại Thành phố H, nhu cầu tuyển dụng lao động cuối năm ở một số ngành nghề đang sôi động. Nhiều doanh nghiệp trên địa bàn cho biết họ gặp nhiều khó khăn trong tuyển dụng lao động. Công ty cổ phần Sản xuất Container đang cần tuyền 650 lao động... Tuy nhiên, sau ba tháng nhiều hồ sơ ứng tuyển không đạt yêu cầu. Công ty N cũng đang thông báo tuyển 127 lao động cho các vị trí kĩ thuật viên: thuỷ lực, cơ khí, sơn dầu, máy lạnh, cửa cuốn, lao động phổ thông...',
        stem: 'Câu 6. Theo thông tin trên, ngành nghề nào đang có nhu cầu tuyển dụng lao động nhiều nhất vào cuối năm?',
        options: ['A. Ngành dịch vụ.', 'B. Ngành công nghiệp.', 'C. Ngành nông nghiệp.', 'D. Ngành công nghệ thông tin.'],
        answerIndex: 1
      },
      {
        id: 'mcq-b7-7',
        type: 'mcq',
        lesson: 'Bài 7 (CĐ5)',
        stem: 'Câu 7. Theo thông tin trên, nguyên nhân nào khiến các doanh nghiệp tại Thành phố H gặp khó khăn trong việc tuyển dụng lao động?',
        options: [
          'A. Không có ứng viên nộp hồ sơ tuyển dụng.',
          'B. Hồ sơ ứng tuyển không đạt yêu cầu.',
          'C. Doanh nghiệp không có chế độ đãi ngộ tốt.',
          'D. Chính sách tuyển dụng không rõ ràng.'
        ],
        answerIndex: 1
      },
      {
        id: 'mcq-b7-8',
        type: 'mcq',
        lesson: 'Bài 7 (CĐ5)',
        stem: 'Câu 8. Thông tin trên phản ánh đúng xu hướng tuyển dụng lao động nào sau đây ở Việt Nam?',
        options: [
          'A. Lao động trong ngành công nghiệp tăng.',
          'B. Lao động trong ngành dịch vụ tăng.',
          'C. Lao động trong ngành nông nghiệp tăng.',
          'D. Lao động trong khu vực công tăng.'
        ],
        answerIndex: 0
      },
      {
        id: 'mcq-b7-9',
        type: 'mcq',
        lesson: 'Bài 7 (CĐ5)',
        stem: 'Câu 9. Nhu cầu tuyển dụng lao động cuối năm của các doanh nghiệp và số hồ sơ ứng tuyển vào các doanh nghiệp tại thành phố H là biểu hiện của mối quan hệ giữa',
        options: [
          'A. thị trường lao động và thị trường tiền tệ.',
          'B. thị trường lao động và thị trường tài chính.',
          'C. thị trường lao động và thị trường việc làm.',
          'D. thị trường việc làm và thị trường doanh nghiệp.'
        ],
        answerIndex: 2
      },
      {
        id: 'mcq-b7-10',
        type: 'mcq',
        lesson: 'Bài 7 (CĐ5)',
        passage: 'Theo bản tin thị trường lao động Việt Nam quý III năm 2022: Năm nhóm ngành có nhu cầu tuyển dụng nhiều nhất: công nghiệp chế tạo; thông tin và truyền thông; bán buôn, bán lẻ...; hoạt động tài chính, ngân hàng và bảo hiểm; hoạt động chuyên môn khoa học và công nghệ...',
        stem: 'Câu 10. Xu hướng tuyển dụng lao động trong thông tin trên là',
        options: [
          'A. Lao động trong các ngành công nghiệp và dịch vụ tăng.',
          'B. Lao động trong các ngành nông nghiệp và công nghiệp tăng.',
          'C. Lao động trong ngành dịch vụ và nông nghiệp tăng.',
          'D. Lao động trong ngành dịch vụ và công nghiệp giảm.'
        ],
        answerIndex: 0
      },
      {
        id: 'mcq-b7-11',
        type: 'mcq',
        lesson: 'Bài 7 (CĐ5)',
        passage: 'Theo bản tin thị trường lao động Việt Nam quý III năm 2022: Năm nhóm ngành có nhu cầu tuyển dụng nhiều nhất: công nghiệp chế tạo; thông tin và truyền thông; bán buôn, bán lẻ, sửa chữa ô tô, mô tô, xe máy và xe có động cơ khác; hoạt động tài chính, ngân hàng và bảo hiểm; hoạt động chuyên môn khoa học và công nghệ. Năm nghề có nhu cầu tuyển dụng nhiều nhất: tài chính, kế toán, nhân viên phần mềm, ngân hàng, marketing. Năm nghề người lao động đi tìm việc nhiều nhất: lao động kĩ thuật trong công nghiệp, hành chính, bán hàng trong lĩnh vực bất động sản, tiếp thị kĩ thuật số bán hàng, y tế và chăm sóc sức khoẻ. Dự báo nhu cầu việc làm sẽ tăng ở một số ngành: sản xuất phương tiện vận tải, sản xuất sản phẩm điện tử.',
        stem: 'Câu 11. Thông tin trên phản ánh không đúng xu thế tuyển dụng lao động nào dưới đây?',
        options: [
          'A. Lao động chưa qua đào tạo ngày một tăng.',
          'B. Lao động được đào tạo ngày một tăng.',
          'C. Lao động chưa qua đào tạo chiếm ưu thế.',
          'D. Lao động ở lĩnh vực nông nghiệp tăng.'
        ],
        answerIndex: 3
      },

      // ==================== TRẮC NGHIỆM - BÀI 8 (Văn hóa tiêu dùng - Chủ đề 6) ====================
      {
        id: 'mcq-b8-1',
        type: 'mcq',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Khu chung cư Z mới đón nhận thêm cô L, một nhân viên ngân hàng vui vẻ, cở mở. Chị N là cựu thành viên khu chung cư đã đề nghỉ kết nạp cô L vào hội phụ nữ của khu, với mục tiêu xây dựng phong cách tiêu dùng văn hóa. Bà G, chi K là một trong những thành viên tích cực nhất của phong trào này. Mỗi ngày các bà, các mẹ, các chị, em trong khu đều trao đôi trong nhóm zalo chung về những loại hàng hóa dịch vụ mà gia đình mình sử dụng, từ đó giúp nhau có cái nhìn đúng về các loại hàng hóa nên dùng, không nên dùng để đảm bảo chất lượng cuộc sống. Chị N vừa mua gói Bảo hiểm nhân thọ cho con gái 1 tuổi của mình, chị chia sẻ, mỗi ngày chị chỉ cần tiết kiệm 30.000 là con gái chị sẽ yên tâm được công ty AIA bảo vệ, chăm sóc sức khỏe. Cô L, mỗi ngày đều tìm đến những địa điểm cung cấp rau củ quả sản xuất theo công nghệ VietGap để mua rau cho gia đình, có khi còn mua cho cả dãy trong khu chung cư. Có lợi thế về mặt thời gian khi vừa nghỉ hưu, bà G luôn dậy sớm tập thể dục, tắt đèn đường cho khu phố đồng thời lau dọn những chỗ còn thấy chưa img về mặt dọn dẹp. Chị K, bận rộn với công việc kinh doanh online, lười dọn rác nhưng cũng luôn không quên cảm ơn tất cả mọi người về sự hỗ trợ của họ trong quá trình mình sinh sống tại khu chung cư.',
        stem: 'Câu 1. Tiêu dùng không có văn hóa thường có biểu hiện',
        options: ['A. chi tiêu hợp lý, có kế hoạch.', 'B. sử dụng sản phẩm đúng cách.', 'C. mua hàng nhái giá phải chăng.', 'D. tôn trọng quyền riêng tư của người khác.'],
        answerIndex: 2
      },
      {
        id: 'mcq-b8-2',
        type: 'mcq',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Khu chung cư Z mới đón nhận thêm cô L, một nhân viên ngân hàng vui vẻ, cở mở. Chị N là cựu thành viên khu chung cư đã đề nghỉ kết nạp cô L vào hội phụ nữ của khu, với mục tiêu xây dựng phong cách tiêu dùng văn hóa. Bà G, chi K là một trong những thành viên tích cực nhất của phong trào này. Chị N tiết kiệm mua bảo hiểm nhân thọ; cô L mua rau VietGap; bà G tắt đèn đường, dọn dẹp; chị K bận kinh doanh online, lười dọn rác.',
        stem: 'Câu 2. Hành vi nào sau đây không phải là hành vi tiêu dùng có văn hóa?',
        options: [
          'A. Chị N tiết kiệm mỗi ngày 30.000 để mua bảo hiểm nhân thọ cho con.',
          'B. Cô L chỉ sử dụng rau, quả sản xuất theo công nghệ VietGap.',
          'C. Bà G luôn dậy sớm tập thể dục và chịu trách nhiệm tắt đèn đường cho khu dân cư.',
          'D. Chị K tham gia kinh doanh online và lười dọn rác.'
        ],
        answerIndex: 3
      },
      {
        id: 'mcq-b8-3',
        type: 'mcq',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Ngày 6/4, tại Hà Nội, Ban Chỉ đạo Trung ương Cuộc vận động “Người Việt Nam ưu tiên dùng hàng Việt Nam” tổ chức Hội nghị đánh giá kết quả cuộc vận động năm 2022 và triển khai nhiệm vụ năm 2023. Đồng chí Đỗ Văn Chiến, Bí thư Trung ương Đảng, Chủ tịch Ủy ban Trung ương Mặt trận Tổ quốc Việt Nam, Trưởng Ban Chỉ đạo Trung ương Cuộc vận động chủ trì hội nghị.',
        stem: 'Câu 3. Cuộc vận động “Người Việt Nam ưu tiên dùng hàng Việt Nam do tổ chức nào chủ trương triển khai?',
        options: [
          'A. Đảng cộng sản Việt Nam.',
          'B. Nhà nước Cộng hòa Xã hội Chủ nghĩa Việt Nam.',
          'C. Mặt trận Tổ quốc Việt Nam.',
          'D. Hội bảo vệ người tiêu dùng Việt Nam.'
        ],
        answerIndex: 0
      },
      {
        id: 'mcq-b8-4',
        type: 'mcq',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Các tỉnh, thành phố đã có nhiều hình thức, chương trình tuyên truyền phong phú, nội dung đổi mới, cách làm sáng tạo, vận động bằng nhiều hình thức lồng ghép, tiếp tục mở các chuyên mục nhận biết “hàng thật, hàng giả”, “tự hào Việt”, ban hành tài liệu hỏi-đáp về Cuộc vận động, nhằm nâng cao nhận thức của người tiêu dùng về hàng Việt Nam; tổ chức các lễ hội, hội chợ triển lãm, đưa hàng về nông thôn phục vụ Tết Nguyên đán.',
        stem: 'Câu 4. Mục đích của cuộc vận động “Người Việt Nam ưu tiên dùng hàng Việt Nam là gì?',
        options: [
          'A. Tổ chức các lễ hội, hội chợ triển lãm ở các Tỉnh thành.',
          'B. Đưa hàng về nông thôn phục vụ trong các dịp lễ tết',
          'C. Mở ra các hình thức bán hàng mới phong phú, đang dạng.',
          'D. Nâng cao nhận thức của người tiêu dùng về hàng Việt Nam.'
        ],
        answerIndex: 3
      },
      {
        id: 'mcq-b8-5',
        type: 'mcq',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Tiếp tục mở các chuyên mục nhận biết “hàng thật, hàng giả”, “tự hào Việt”, ban hành tài liệu hỏi-đáp về Cuộc vận động, nhằm nâng cao nhận thức của người tiêu dùng về hàng Việt Nam; tổ chức các lễ hội, hội chợ triển lãm, đưa hàng về nông thôn phục vụ Tết Nguyên đán.',
        stem: 'Câu 5. Những việc làm nào sẽ ảnh hưởng(không tốt tới cuộc vận động “Người Việt Nam ưu tiên dùng hàng Việt Nam”?',
        options: [
          'A. Học nhận biết “hàng thật, hàng giả”.',
          'B. Tổ chức chương trình “tự hào Việt”.',
          'C. Mượn nhân mác của công ty nổi tiếng.',
          'D. Tham gia các hội chợ triển lãm hàng Việt.'
        ],
        answerIndex: 2
      },
      {
        id: 'mcq-b8-6',
        type: 'mcq',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Một số đơn vị, doanh nghiệp như: Siêu thị Co.op Mart Thanh Hà (Công ty TNHH TM&DV Sài Gòn – Phan Rang), Công ty TNHH Thương mại và Dịch vụ Trúc Nguyên, Công ty TNHH Dược phẩm Thương mại Thy Thy, Công ty TNHH Thương mại và Dịch vụ Phượng Định, Doanh nghiệp tư nhân Thương mại Hưng Phú... đã tham gia chương trình một cách tích cực.',
        stem: 'Câu 6. Trong thông tin trên, công ty nào đã chưa tham gia vào cuộc vận động “Người Việt Nam ưu tiên dùng hàng Việt Nam”?',
        options: [
          'A. Công ty dầu mỏ Saudi Aramco.',
          'B. Siêu thị Co.op Mart.',
          'C. Công ty TNHH Thương mại và Dịch vụ Trúc Nguyên.',
          'D. Công ty TNHH Dược phẩm - Thương mại Thy Thy.'
        ],
        answerIndex: 0
      },
      {
        id: 'mcq-b8-7',
        type: 'mcq',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Thông qua các chuyến bán hàng lưu động, phiên chợ “Đưa hàng Việt về nông thôn” và các đại lý, cửa hàng bán lẻ của mình, những doanh nghiệp này đã đưa hàng trăm nghìn tấn hàng hóa Việt đến các xã miền núi, vùng sâu, vùng xa. Vào dịp Tết Nguyên đán, các công ty còn tham gia bình ổn giá, khuyến mãi, giảm giá, tặng quà.',
        stem: 'Câu 7. Trong thông tin trên, các công ty, doanh nghiệp đã không sử dụng phương thức nào sau đây để chăm sóc khách hàng, kích cầu nền kinh tế?',
        options: [
          'A. Mở các chuyến bán hàng lưu động.',
          'B. Tạo phiên chợ “Đưa hàng Việt về nông thôn”.',
          'C. Xây dựng siêu thị tại các thành phố lớn.',
          'D. Đưa hàng về các xã miền núi vùng sâu vùng xa.'
        ],
        answerIndex: 2
      },
      {
        id: 'mcq-b8-8',
        type: 'mcq',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Vào dịp Tết Nguyên đán, các công ty, doanh nghiệp này còn tham gia thực hiện tốt chương trình bình ổn giá các mặt hàng thiết yếu, tổ chức các chương trình khuyến mãi, giảm giá, tặng quà, để kích cầu người tiêu dùng sử dụng hàng Việt Nam sản xuất và sản phẩm đặc thù của địa phương.',
        stem: 'Câu 8. Cách thức nào không phải là cách thức cơ bản các công ty sử dụng để thu hút người tiêu dùng?',
        options: [
          'A. Chương trình bình ổn giá.',
          'B. Chương trình giảm giá.',
          'C. Chương trình khuyến mãi.',
          'D. Chương trình đầu cơ.'
        ],
        answerIndex: 3
      },
      {
        id: 'mcq-b8-9',
        type: 'mcq',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Ý thức được việc tham gia Cuộc vận động “Người Việt Nam ưu tiên dùng hàng Việt Nam” là cơ hội để quảng bá và nâng cao uy tín, thương hiệu của doanh nghiệp với người tiêu dùng, nhiều doanh nghiệp đã đưa hàng Việt về vùng sâu vùng xa, bình ổn giá, khuyến mãi, giảm giá, tặng quà.',
        stem: 'Câu 9. Biện pháp nào chưa được thực hiện trong xây dựng văn hóa tiêu dùng ở tình huống trên?',
        options: [
          'A. Nhà nước có chủ trường, chính sách kinh tế phù hợp.',
          'B. Các doanh nghiệp chủ động chiến lược sản xuất kinh doanh.',
          'C. Nhân dân hướng tới những giá trị cốt lõi truyền thống.',
          'D. Doanh nghiệp đón đầu nhu cầu, thị hiếu tiêu dùng mới.'
        ],
        answerIndex: 0
      },
      {
        id: 'mcq-b8-10',
        type: 'mcq',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Là một nhà kinh doanh có kinh nghiệm lâu năm trong việc kinh doanh đồ gỗ, mỹ nghệ, anh C rất hứng thú với hình thức kinh doanh mới kinh doanh online thông qua các kênh như Facebook, Zalo, Tiktok, Youtoube. Anh C đã dành 3 tháng để đăng ký khoá học Kinh doanh online ở Hà Nội, chủ động tự tìm hiểu Luật, nghị định, thông tư về kinh doanh online, đăng ký thành lập Công ty TNHH CK.',
        stem: 'Câu 10. Công ty TNHH CK hoạt động trong lĩnh vực nào?',
        options: ['A. Kinh doanh online', 'B. Kinh doanh đồ gỗ, mỹ nghệ.', 'C. Kinh doanh trên nền tảng công nghệ.', 'D. Kinh doanh lĩnh vực tư vấn Luật.'],
        answerIndex: 1
      },
      {
        id: 'mcq-b8-11',
        type: 'mcq',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Để tạo lợi thế trong cạnh tranh đến từ các công ty khác, anh C đã lên kế hoạch sản xuất các sản phẩm thân thiện với môi trường, vừa chất lượng, giá cả phải chăng, vừa phù hợp với tâm lý tiêu dùng người Việt.',
        stem: 'Câu 11. Anh C đã không sử dụng những biện pháp xây dựng văn hóa tiêu dùng nào?',
        options: [
          'A. Chủ động xây dựng chiến lược kinh doanh.',
          'B. Đón đầu nhu cầu, thị hiếu của người tiêu dùng.',
          'C. Hướng tới sản xuất những sản phẩm thân thiện với môi trường.',
          'D. Hướng tới mục tiêu lợi nhuận bỏ qua yếu tố môi trường.'
        ],
        answerIndex: 3
      },
      {
        id: 'mcq-b8-12',
        type: 'mcq',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Là một nhà kinh doanh có kinh nghiệm lâu năm trong việc kinh doanh đồ gỗ, mỹ nghệ, anh C rất hứng thú với hình thức kinh doanh mới kinh doanh online... công ty làm ăn phát đạt, lợi nhuận sau thuế gần hai chục tỷ đồng trong năm đầu tiên.',
        stem: 'Câu 12. Trong tình huống trên, biện pháp xây dựng văn hóa tiêu dùng nào chưa được thực hiện trong?',
        options: [
          'A. Doanh nghiệp chủ động chiến lược sản xuất kinh doanh.',
          'B. Nhà nước cần có chủ trương chính sách kinh tế phù hợp.',
          'C. Doanh nghiệp đón đầu nhu cầu, thị hiếu tiêu dùng mới.',
          'D. Nhân dân thay đổi nhận thức và hành động vì cộng đồng.'
        ],
        answerIndex: 1
      },

      // ==================== ĐÚNG/SAI - BÀI 1 (Cạnh tranh) ====================
      {
        id: 'tf-b1-1',
        type: 'tf',
        lesson: 'Bài 1',
        passage: 'Cuộc chạy đua giành thị phần nước mắm đang trở nên gay gắt khi các hãng nước mắm truyền thống tiến hành thay đổi mẫu mã, khẩu vị, trong khi thương hiệu lớn tiếp tục gia tăng đầu tư...',
        stem: 'Câu 1. Đọc đoạn thông tin sau: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Các doanh nghiệp sản xuất nước mắm có nhiều hoạt động đấu tranh giành thị phần đó chính là sự cạnh tranh.', isTrue: true },
          { label: 'b. Sự ganh đua của các doanh nghiệp nước mắm mục đích là vì lợi nhuận.', isTrue: true },
          { label: 'c. Cạnh tranh giữa các doanh nghiệp nước mắm là sự chia sẻ lợi nhuận cho nhau.', isTrue: false },
          { label: 'd. Mở rộng quy mô sản xuất, quảng cáo rầm rộ chính là hoạt động cạnh không tranh lành mạnh của các doanh nghiệp sản xuất nước mắm.', isTrue: false }
        ]
      },
      {
        id: 'tf-b1-2',
        type: 'tf',
        lesson: 'Bài 1',
        passage: 'Từ tháng 4-2023 đến nay, Công ty CP Di chuyển Xanh và Thông minh (GSM) đã triển khai rầm rộ việc đưa ô tô điện vào khai thác trong lĩnh vực taxi...',
        stem: 'Câu 2. Đọc đoạn thông tin sau: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Sự ra đời hãng xe điện tạo ra sự cạnh tranh giữa các hãng taxi.', isTrue: true },
          { label: 'b. Cạnh tranh luôn tồn tại giữa các hãng taxi.', isTrue: true },
          { label: 'c. Sự cạnh tranh giữa các hãng taxi mang lại nhiều lợi ích cho khách hàng.', isTrue: true },
          { label: 'd. Cạnh tranh giữa các hãng taxi không mang lại lợi ích cho nền kinh tế.', isTrue: false }
        ]
      },
      {
        id: 'tf-b1-3',
        type: 'tf',
        lesson: 'Bài 1',
        passage: 'Theo xu thế nâng cao chất lượng của thị trường giày dép thế giới, các yêu cầu về giày dép xuất khẩu ở hầu hết các thị trường sẽ ngày càng trở nên khắt khe hơn...',
        stem: 'Câu 3: Đọc đoạn thông tin sau: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Trong thông tin trên, để nâng cao năng lực cạnh tranh, doanh nghiệp giày dép Việt Nam cần tìm thật nhiều nguồn nguyên liệu giá rẻ không cần chú ý nhiều chất lượng.', isTrue: false },
          { label: 'b. Doanh nghiệp giày dép Việt Nam đã ứng dụng thành tựu khoa học kỹ thuật để nâng cao chất lượng sản phẩm đó chính là vai trò của cạnh tranh.', isTrue: true },
          { label: 'c. Nguyên nhân dẫn đến cạnh tranh thị trường giày dép là sự tồn tại nhiều doanh nghiệp giày dép có điều kiện sản xuất, kinh doanh giống nhau.', isTrue: false },
          { label: 'd. Mục đích nâng cao năng lực cạnh tranh của các doanh nghiệp giày dép là vì lợi nhuận.', isTrue: true }
        ]
      },
      {
        id: 'tf-b1-4',
        type: 'tf',
        lesson: 'Bài 1',
        passage: 'Thị trường điện máy của Việt Nam trong thời gian qua đã có những bước phát triển mạnh mẽ về doanh số cũng như số lượng các doanh nghiệp bán lẻ tham gia vào thị trường...',
        stem: 'Câu 4: Đọc đoạn thông tin sau: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Các doanh doanh nghiệp thay đổi chiến lược tiếp thị ngày càng chuyên nghiệp hơn chính là biểu hiện của cạnh tranh lành mạnh.', isTrue: true },
          { label: 'b. Do điều kiện sản xuất giống nhau là một trong những nguyên nhân dẫn đến cạnh tranh giữa các doanh nghiệp điện máy.', isTrue: false },
          { label: 'c. Vai trò của cạnh tranh đã giúp các doanh nghiệp điện máy sáng tạo hơn trong sản xuất và tiêu thụ sản phẩm.', isTrue: true },
          { label: 'd. Mục tiêu cạnh tranh giữa các doanh nghiệp điện máy là giành thật nhiều lợi nhuận.', isTrue: true }
        ]
      },
      {
        id: 'tf-b1-5',
        type: 'tf',
        lesson: 'Bài 1',
        passage: 'Thị trường bột giặt Việt Nam trong mấy năm gần đây thực sự trở thành một “chiến trường” cạnh tranh khốc liệt...',
        stem: 'Câu 5. Đọc đoạn thông tin sau: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Sự ganh đua giữa các hãng bột giặt là sự cạnh tranh.', isTrue: true },
          { label: 'b. Cắt giảm chi phí sản xuất để giảm chi phí mua hàng cho người tiêu dùng là chiến lược cạnh tranh lành mạnh.', isTrue: true },
          { label: 'c. Có điều kiện sản xuất độc lập và lợi ích giống nhau là nguyên nhân dẫn đến cạnh tranh giữa các hãng bột giặt.', isTrue: false },
          { label: 'd. Các doanh nghiệp bột giặt muốn thành công phải tìm cách làm cho đối thủ của mình suy yếu.', isTrue: false }
        ]
      },
      {
        id: 'tf-b1-6',
        type: 'tf',
        lesson: 'Bài 1',
        passage: 'Xoài cát Hòa Lộc là một trong những giống cây ăn trái đặc sản nổi tiếng của miệt vườn Tiền Giang...',
        stem: 'Câu 6: Đọc đoạn thông tin sau: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Người dân trồng xoài cát Hòa Lộc áp dụng các biện pháp khoa học kỹ thuật, nâng cao năng suất cây trồng chính là nguyên nhân của cạnh tranh.', isTrue: false },
          { label: 'b. Cạnh tranh có vai trò thúc đẩy người nông dân trồng xoài cát Hòa Lộc áp dụng biện pháp khoa học kỹ thuật theo hướng GAP.', isTrue: true },
          { label: 'c. Ứng dụng nhiều thành tựu khoa họa kỹ thuật để người trồng xoài cát Hòa Lộc thu được nhiều lợi nhuận.', isTrue: true },
          { label: 'd. Tăng chất lượng, sản lượng xoài cát Hòa Lộc đáp ứng tốt hơn nhu cầu người tiêu dùng chính là vai trò cuả cạnh tranh.', isTrue: true }
        ]
      },
      {
        id: 'tf-b1-7',
        type: 'tf',
        lesson: 'Bài 1',
        passage: 'Với chiến lược trở thành tập đoàn văn phòng phẩm lớn số 1, Tập đoàn Thiên Long đã thực hiện việc kiện toàn và mở rộng hệ thống phân phối...',
        stem: 'Câu 7. Đọc đoạn thông tin sau: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Sự ganh đua để trở thành tập đoàn văn phòng phẩm lớn số 1 là sự cạnh tranh của tập đoàn Thiên Long.', isTrue: true },
          { label: 'b. Tập đoàn Thiên Long mở rộng nhiều hệ thống phân phối là biểu hiện cạnh tranh không lành mạnh.', isTrue: false },
          { label: 'c. Tập đoàn Thiên Long cũng đã thiết lập và quản lý rất tốt kênh phân phối thương mại hiện đại chính là vai trò của cạnh tranh.', isTrue: true },
          { label: 'd. Kinh doanh hiệu quả của Tập đoàn Thiên Long đã góp phần thúc đẩy kinh tế đất nước phát triển.', isTrue: true }
        ]
      },
      {
        id: 'tf-b1-8',
        type: 'tf',
        lesson: 'Bài 1',
        passage: 'Hai doanh nghiệp X và P cùng kinh doanh các loại nước giải khát. Vừa qua, doanh nghiệp X ra mắt sản phẩm với hương vị và mẫu mã mới...',
        stem: 'Câu 8. Đọc đoạn thông tin sau: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Hoạt động ra mắt sản phẩm mới của hai doanh nghiệp là sự cạnh tranh trong kinh tế.', isTrue: true },
          { label: 'b. Doanh nghiệp P ra mắt sản phẩm tương tự doanh nghiệp X là cạnh tranh không lành mạnh.', isTrue: false },
          { label: 'c. Sự ganh đua giữa hai doanh nghiệp X và P gọi là cạnh tranh lành mạnh.', isTrue: true },
          { label: 'd. Việc thay đổi thiết kế, kiểu dáng, mẫu mã sản phẩm của các doanh nghiệp nhằm thu hút khách hàng.', isTrue: true }
        ]
      },
      {
        id: 'tf-b1-9',
        type: 'tf',
        lesson: 'Bài 1',
        passage: 'Gia đình ông H có cửa hàng bán bánh ngọt ở thị trấn. Vừa qua, trên mạng internet xuất hiện thông tin cửa hàng nhà ông sử dụng phụ gia không rõ nguồn gốc...',
        stem: 'Câu 9. Đọc đoạn thông tin sau: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Việc tung tin thất thiệt làm ảnh hưởng đến doanh nghiệp trong kinh doanh là cạnh trạnh không lành mạnh.', isTrue: true },
          { label: 'b. Việc tung tin thất thiệt làm ảnh hưởng đến doanh nghiệp trong kinh doanh không vi phạm pháp luật.', isTrue: false },
          { label: 'c. Cửa hàng của gia đình ông H cần phải đính chính tin đồn để củng cố niềm tin của khách hàng.', isTrue: true },
          { label: 'd. Hành vi tranh giành khách hàng bằng cách phá hoại các đối thủ là cạnh tranh không lành mạnh.', isTrue: true }
        ]
      },
      {
        id: 'tf-b1-10',
        type: 'tf',
        lesson: 'Bài 1',
        passage: 'Để thu hút khách hàng, ngân hàng Y đã phát triển nhiều sản phẩm với nhiều chương trình khuyến mãi đa dạng đi kèm...',
        stem: 'Câu 10. Đọc đoạn thông tin sau: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Ngân hàng Y đã thực hiện tốt khâu chăm sóc khách hàng.', isTrue: true },
          { label: 'b. Người tiêu dùng là người nhận được nhiều lợi ích từ chương trình khuyến mãi của ngân hàng.', isTrue: true },
          { label: 'c. Việc làm của ngân hàng Y là cạnh tranh không lành mạnh trong kinh doanh.', isTrue: false },
          { label: 'd. Việc làm của ngân hàng Y là để thu hút nhiều khách hàng và giành nhiều hợp đồng hơn.', isTrue: true }
        ]
      },

      // ==================== ĐÚNG/SAI - BÀI 3 (Lạm phát) ====================
      {
        id: 'tf-b3-1',
        type: 'tf',
        lesson: 'Bài 3',
        passage: 'Để kiềm chế lạm phát, căn cứ vào tờ trình của Chính phủ, Quốc hội đã quyết định giảm mức thuế BVMT 1.700 đồng/lít...',
        stem: 'Câu 1. Đúng/Sai: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Việc giảm giá các mặt hàng là do nhu cầu của người dân giảm.', isTrue: false },
          { label: 'b. Nhà nước sử dụng thuế để kiềm chế lạm phát.', isTrue: true },
          { label: 'c. Quốc hội là cơ quan ra quyết định giảm mức thuế.', isTrue: true },
          { label: 'd. Việc giảm giá chỉ là tạm thời.', isTrue: false }
        ]
      },
      {
        id: 'tf-b3-2',
        type: 'tf',
        lesson: 'Bài 3',
        passage: 'Năm 1985, chỉ số CPI tăng đến 92%, năm 1986 lên tới 775%, nền kinh tế bước vào thời kỳ lạm phát dữ dội...',
        stem: 'Câu 2. Đúng/Sai: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Mức độ lạm phát nói trên thể hiện lạm phát phi mã.', isTrue: true },
          { label: 'b. Giá cả trong thời kỳ lạm phát phi mã giữ ổn định.', isTrue: false },
          { label: 'c. Lạm phát phi mã làm cho đồng tiền bị mất giá.', isTrue: true },
          { label: 'd. Tình hình hàng hóa trong thời kỳ 1985-1986 được bình ổn', isTrue: false }
        ]
      },
      {
        id: 'tf-b3-3',
        type: 'tf',
        lesson: 'Bài 3',
        passage: 'Cuối năm 2010, lạm phát hai con số kéo dài 13 tháng đến tháng 10.2011 khiến CPI tăng 11,75% năm 2010 và 18,13% năm 2011...',
        stem: 'Câu 3. Đúng/Sai: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Lạm phát vừa phải sẽ kích thích sản xuất kinh doanh phát triển.', isTrue: true },
          { label: 'b. Chính phủ đóng vai trò quan trọng trong việc kiềm chế và kiểm soát lạm phát.', isTrue: true },
          { label: 'c. Nền kinh tế sẽ kém phát triển nếu giảm chỉ số giá tiêu dùng.', isTrue: false },
          { label: 'd. Lạm phát năm 2011 là thể hiện mức độ lạm phát vừa phải.', isTrue: false }
        ]
      },
      {
        id: 'tf-b3-4',
        type: 'tf',
        lesson: 'Bài 3',
        passage: 'Theo báo cáo của chính phủ, từ đầu năm 2022 đến cuối tháng 6, giá xăng dầu được điều chỉnh tăng cao dần...',
        stem: 'Câu 4. Đúng/Sai: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Chi phí đầu vào tăng là một trong những nguyên nhân dẫn đến lạm phát.', isTrue: true },
          { label: 'b. Giá xăng dầu tăng ngành vận tải chịu thiệt hại nặng nề nhất.', isTrue: true },
          { label: 'c. Giá cả tăng làm cho kinh tế phát triển nhanh hơn.', isTrue: false },
          { label: 'd. Kinh doanh trực tuyến không bị ảnh hưởng bởi cơn bão giá xăng dầu.', isTrue: false }
        ]
      },
      {
        id: 'tf-b3-5',
        type: 'tf',
        lesson: 'Bài 3',
        passage: 'Trong năm 2023, CPI tháng Một tăng cao với 4,89%, áp lực lạm phát rất lớn nhưng sau đó đã giảm dần... bình quân cả năm 2023 lạm phát ở mức 3,25%...',
        stem: 'Câu 5. Đúng/Sai: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Chỉ số lạm phát 3,25% thể hiện lạm phát vừa phải.', isTrue: true },
          { label: 'b. Khi lạm phát ở mức vừa phải nền kinh tế không có nhiều biến động.', isTrue: true },
          { label: 'c. Nhu cầu tiêu dùng của người dân tăng cao giúp kiểm soát lạm phát.', isTrue: false },
          { label: 'd. Giá cả thế giới không có ảnh hưởng đến giá cả ở nước ta.', isTrue: false }
        ]
      },
      {
        id: 'tf-b3-6',
        type: 'tf',
        lesson: 'Bài 3',
        passage: 'Theo tổng cục Thống kê, năm 2021, lạm phát ở Việt Nam được kiểm soát ở mức thấp là 1,84%...',
        stem: 'Câu 6. Đúng/Sai: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Chỉ số 1,84% biểu hiện mức độ lạm phát vừa phải.', isTrue: true },
          { label: 'b. Chi phí sản xuất tăng làm cho giá sản phẩm tăng.', isTrue: true },
          { label: 'c. Chỉ số lạm phát thấp biểu hiện nền kinh tế chậm phát triển.', isTrue: false },
          { label: 'd. Giá nguyên liệu tăng hay giảm không ảnh hưởng đến sự phát triển nền kinh tế.', isTrue: false }
        ]
      },
      {
        id: 'tf-b3-7',
        type: 'tf',
        lesson: 'Bài 3',
        passage: 'Điều 3 Luật Ngân hàng Nhà nước năm 2010 quy định một số nội dung liên quan đến lạm phát...',
        stem: 'Câu 7. Đúng/Sai: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Chỉ số giá tiêu dùng không liên quan đến mức độ lạm phát.', isTrue: false },
          { label: 'b. Bất kể cơ quan nào cũng có thể quyết định chỉ tiêu lạm phát.', isTrue: false },
          { label: 'c. Quốc hội đưa ra chỉ tiêu lạm phát dựa trên việc thực hiện chính sách tiền tệ quốc gia.', isTrue: true },
          { label: 'd. Khi đưa ra chỉ tiêu lạm phát chỉ cần dựa vào chỉ tiêu của năm trước đó không cần dựa vào tình hình kinh tế hiện tại.', isTrue: false }
        ]
      },
      {
        id: 'tf-b3-8',
        type: 'tf',
        lesson: 'Bài 3',
        passage: 'Tại quốc gia T, nhu cầu du lịch vào dịp cuối năm rất lớn nên nhu cầu mua sắm hàng hoá, dịch vụ và giá nguyên vật liệu đầu vào tăng dần...',
        stem: 'Câu 8. Đúng/Sai: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Chi phí nguyên liệu đầu vào cùng với tác động thị trường thế giới làm cho lạm phát tăng', isTrue: true },
          { label: 'b. Giá cả hàng hóa tăng một phần nguyên nhân là do nhu cầu của người tiêu dùng tăng.', isTrue: true },
          { label: 'c. Giá cả tăng làm cho nhu cầu du lịch của người dân giảm.', isTrue: false },
          { label: 'd. Giá nguyên liệu đầu vào tăng do thiếu hụt nguyên liệu trong nước.', isTrue: false }
        ]
      },
      {
        id: 'tf-b3-9',
        type: 'tf',
        lesson: 'Bài 3',
        passage: 'Chi phí sản xuất tăng cao gây biến động giá thành sản phẩm, đẩy chi phí sinh hoạt của người dân tăng vọt...',
        stem: 'Câu 9. Đúng/Sai: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Nguyên nhân dẫn đến hiện tượng lạm phát trong thông tin trên là do chi phí sản xuất tăng.', isTrue: true },
          { label: 'b. Giá cả sinh hoạt tăng không ảnh hưởng đến nhu cầu tiêu dùng.', isTrue: false },
          { label: 'c. Anh D sẽ phải giảm nhu cầu một số mặt hàng không thiết yếu do giá cả tăng.', isTrue: true },
          { label: 'd. Giá cả không bị biến động do sự thay đổi của chi phí sản xuất.', isTrue: false }
        ]
      },

      // ==================== ĐÚNG/SAI - BÀI 7 (Chủ đề 5) ====================
      {
        id: 'tf-b7-1',
        type: 'tf',
        lesson: 'Bài 7 (CĐ5)',
        passage: 'Trong quý I năm 2022, trong tổng số 50,0 triệu lao động có việc làm tại Việt Nam, lao động trong khu vực dịch vụ chiếm tỉ trọng 38,7%...',
        stem: 'Câu 1. Đúng/Sai: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Xu hướng lao động trong khu vực nông nghiệp đang tăng nhanh.', isTrue: false },
          { label: 'b. Lao động trong khu vực công nghiệp đang chiếm tỉ trọng cao nhất.', isTrue: false },
          { label: 'c. Lao động trong khu vực nông, lâm nghiệp và thuỷ sản giảm.', isTrue: true },
          { label: 'd. So với khu vực công nghiệp và xây dựng, lao động trong ngành dịch vụ đang tăng mạnh là phù hợp với xu hướng tuyển dụng lao động của thị trường.', isTrue: true }
        ]
      },
      {
        id: 'tf-b7-2',
        type: 'tf',
        lesson: 'Bài 7 (CĐ5)',
        passage: 'Sáng ngày 19/9, tại Hà Nội, Trung tâm Dịch vụ việc làm Hà Nội phối hợp với Trung tâm Dịch vụ việc làm các tỉnh... tổ chức phiên giao dịch việc làm trực tuyến...',
        stem: 'Câu 2. Đúng/Sai: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Những thông tin trên là biểu hiện của thị trường lao động.', isTrue: false },
          { label: 'b. Các doanh nghiệp tham gia trong phiên giao dịch việc làm là những chủ thể tìm việc làm.', isTrue: false },
          { label: 'c. Phiên giao dịch việc làm đã cung cấp cụ thể về tiền lương ở các vị trí việc làm khác nhau.', isTrue: false },
          { label: 'd. Thông tin trên chưa thể hiện mối quan hệ giữa thị trường lao động và thị trường việc làm.', isTrue: true }
        ]
      },
      {
        id: 'tf-b7-3',
        type: 'tf',
        lesson: 'Bài 7 (CĐ5)',
        passage: 'Năm 2021, lực lượng lao động từ 15 tuổi trở lên của Việt Nam đạt 50,6 triệu người...',
        stem: 'Câu 3. Đúng/Sai: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Những số liệu trong thông tin trên gắn với thị trường việc làm.', isTrue: false },
          { label: 'b. Số liệu trong thông tin cho thấy cung lao động lớn hơn cầu lao động.', isTrue: true },
          { label: 'c. Tỉ lệ thất nghiệp và tỉ lệ thiếu việc làm của lao động trong độ tuổi là biểu hiện của mối quan hệ giữa thị trường lao động và thị trường việc làm.', isTrue: false },
          { label: 'd. Xu hướng tuyển dụng lao động trong thông tin là lao động chưa qua đào tạo.', isTrue: false }
        ]
      },
      {
        id: 'tf-b7-4',
        type: 'tf',
        lesson: 'Bài 7 (CĐ5)',
        passage: 'Anh H và anh P đọc thông tin niêm yết tuyển dụng của công ty thương mại và kình doanh du lịch X...',
        stem: 'Câu 4. Đúng/Sai: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Các số liệu trong thông tin là biểu hiện của thị trường lao động.', isTrue: true },
          { label: 'b. Việc anh H và anh P đã đăng kí dự tuyển vào công ty thương mại và kinh doanh du lịch X là hoạt động lao động.', isTrue: false },
          { label: 'c. Xu hướng tuyển dụng lao động trong thông tin là lao động giản đơn.', isTrue: true },
          { label: 'd. Các thông tin về độ tuổi, sức khoẻ tốt, nhiệt tình trong công việc là một trong những yếu tố cấu thành của thị trường lao động.', isTrue: true }
        ]
      },
      {
        id: 'tf-b7-5',
        type: 'tf',
        lesson: 'Bài 7 (CĐ5)',
        passage: 'Theo thống kê của tỉnh T, gần 90% các công ty của tỉnh đang có nhu cầu tuyển dụng các ngành kĩ sư, sửa chữa, máy tính, du lịch, công nghệ, kĩ thuật...',
        stem: 'Câu 5. Đúng/Sai: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Thông tin trên phản ánh mối quan hệ giữa thị trường lao động và thị trường việc làm tại tỉnh T.', isTrue: false },
          { label: 'b. Xu hướng tuyển dụng lao động của tỉnh T là lão động trong ngành công nghiệp và dịch vụ.', isTrue: true },
          { label: 'c. Hiện tượng mất cân bằng cung và cầu về lao động ảnh hưởng đến sự phát triển kinh tế - xã hội của tỉnh T.', isTrue: true },
          { label: 'd. Nhu cầu tuyển dụng lao động của các công ty tại tỉnh T chủ yếu là lao động trong lĩnh vực nông nghiệp.', isTrue: false }
        ]
      },
      {
        id: 'tf-b7-6',
        type: 'tf',
        lesson: 'Bài 7 (CĐ5)',
        passage: 'Tại Việt Nam, các loại hình kinh tế đêm đã được triển khai ở một số thành phố lớn thể hiện ở mô hình các khu chợ đêm, phố ăn đêm...',
        stem: 'Câu 6. Đúng/Sai: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Xu hướng tuyển dụng lao động trong thông tin chủ yếu là lao động chất lượng cao.', isTrue: false },
          { label: 'b. Nhu cầu tuyển dụng lao động trong thông tin chủ yếu trong lĩnh vực nông nghiệp.', isTrue: false },
          { label: 'c. Đa số nhu cầu tuyển dụng là lao động trong ngành dịch vụ', isTrue: true },
          { label: 'd. Xu hướng tuyển dụng lao động tại Việt Nam gắn với sự chuyển dịch cơ cấu kinh tế của đất nước.', isTrue: true }
        ]
      },
      {
        id: 'tf-b7-7',
        type: 'tf',
        lesson: 'Bài 7 (CĐ5)',
        passage: 'Theo Bộ LĐ-TB&XH, hàng năm số lao động hết hạn hợp đồng trở về nước khá lớn...',
        stem: 'Câu 7. Đúng/Sai: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Số lao động từ nước ngoài trở về không tìm được việc làm phù hợp là số lao động đang thất nghiệp.', isTrue: true },
          { label: 'b. Nguồn lao động từ nước ngoài trở về là lao động chủ yếu trong lĩnh vực giản đơn.', isTrue: false },
          { label: 'c. Xu hướng tuyển dụng lao động của các doanh nghiệp trong nước là lao động có tay nghề, trình độ.', isTrue: true },
          { label: 'd. Lao động ở nước ngoài trở về không tìm được việc làm phù hợp là do các doanh nghiệp chưa đạt được thoả thuận về tiền công.', isTrue: false }
        ]
      },
      {
        id: 'tf-b7-8',
        type: 'tf',
        lesson: 'Bài 7 (CĐ5)',
        passage: 'Tham gia Ngày hội hướng nghiệp của trường, bạn B được chuyên gia tư vấn về việc chuẩn bị và lựa chọn nghề nghiệp...',
        stem: 'Câu 8. Đúng/Sai: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Bạn B đã tham gia vào thị trường lao động trong Ngày hội hướng nghiệp của trường.', isTrue: false },
          { label: 'b. Tham gia Ngày hội hướng nghiệp của trường, bạn B đã xác định được trách nhiệm của bản thân trong việc tham gia vào thị trường lao động và việc làm trong tương lai.', isTrue: true },
          { label: 'c. Xu hướng tuyển dụng của thị trường lao động trong cuộc cách mạng lần thứ tư chú trọng lao động giản đơn.', isTrue: false },
          { label: 'd. Cuộc cách mạng lần thứ tư tác động mạnh mẽ đến thị trường lao động và việc làm.', isTrue: true }
        ]
      },
      {
        id: 'tf-b7-9',
        type: 'tf',
        lesson: 'Bài 7 (CĐ5)',
        passage: 'Cuộc Cách mạng công nghiệp lần thứ tư làm thay đổi nền tảng, thúc đẩy các nền kinh tế truyền thống chuyển đổi sang kinh tế tri thức...',
        stem: 'Câu 9. Đúng/Sai: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Cuộc Cách mạng công nghiệp lần thứ tư đã tác động đến xu hướng tuyển dụng của thị trường lao động.', isTrue: true },
          { label: 'b. Xu hướng tuyển dụng lao động trong cuộc cách mạng lần thứ tư là lao động chất lượng cao.', isTrue: true },
          { label: 'c. Lao động giản đơn sẽ vẫn chiếm ưu thế trong cuộc cách mạng lần thứ tư.', isTrue: false },
          { label: 'd. Thông tin giúp cho người lao động chuẩn bị các điều kiện tốt nhất để tham gia vào thị trường lao động cho tương lai.', isTrue: true }
        ]
      },
      {
        id: 'tf-b7-10',
        type: 'tf',
        lesson: 'Bài 7 (CĐ5)',
        passage: 'Quá trình hội nhập quốc tế và yêu cầu chuyển đổi số nền kinh tế đã thúc đẩy các doanh nghiệp phải không ngừng đổi mới, sáng tạo...',
        stem: 'Câu 10. Đúng/Sai: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Anh P làm việc tại phòng bán hàng của doanh nghiệp X không phải là việc làm.', isTrue: false },
          { label: 'b. Nhu cầu tuyển dụng lao động của các doanh nghiệp trong thông tin chủ yếu là lao động phổ thông, không cần chuyên môn nghiệp vụ, kỹ năng nghề.', isTrue: false },
          { label: 'c. Quá trình hội nhập quốc tế và yêu cầu chuyển đổi số của nền kinh tế không phù hợp với xu hướng tuyển dụng lao động của thị trường.', isTrue: false },
          { label: 'd. Anh P đã được tham gia vào thị trường lao động và thị trường việc làm.', isTrue: true }
        ]
      },

      // ==================== ĐÚNG/SAI - BÀI 8 (Văn hóa tiêu dùng - Chủ đề 6) ====================
      {
        id: 'tf-b8-1',
        type: 'tf',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Những tháng cuối năm 2024, khi nhu cầu tiêu dùng các loại hàng hóa tăng cao... Doanh nghiệp X đã áp dụng miễn phí túi ni-lông sinh học thân thiện với môi trường...',
        stem: 'Câu 1. Đọc đoạn thông tin sau: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Doanh nghiệp X đã chủ động chiến lược kinh doanh, đón đầu nhu cầu, hướng tới sản xuất xanh, sạch, bền vững.', isTrue: true },
          { label: 'b. Tiêu dùng xanh, không phải là mục đích mà doanh nghiệp X hướng tới.', isTrue: false },
          { label: 'c. Doanh nghiệp X đã tạo được ấn tượng, thiện cảm đối với người tiêu dùng.', isTrue: true },
          { label: 'd. Doanh nghiệp X đã tạo ra sản phẩm, hàng hóa không phù hợp với truyền thống văn hóa dân tộc Việt Nam.', isTrue: false }
        ]
      },
      {
        id: 'tf-b8-2',
        type: 'tf',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Tết Nguyên Đán của Việt Nam được ví như ngày hội mua sắm của người Việt...',
        stem: 'Câu 2. Đọc đoạn thông tin sau: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Việc tiêu dùng quá mức so với thu nhập là một biểu hiện của sự lãng phí.', isTrue: true },
          { label: 'b. Trong ngày Tết cổ truyền, việc người Việt Nam đều chuẩn bị bánh chưng, bánh dày là biểu hiện của hủ tục.', isTrue: false },
          { label: 'c. Người Việt Nam sử dụng hàng Việt Nam là yêu nước và có lòng tự tôn dân tộc.', isTrue: true },
          { label: 'd. Việc mua sắm hàng hóa là điều bắt buộc trong dịp Tết của người Việt.', isTrue: false }
        ]
      },
      {
        id: 'tf-b8-3',
        type: 'tf',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Vấn đề bảo vệ quyền lợi người tiêu dùng đã được coi là một trong những vấn đề quan trọng... Luật Bảo vệ quyền lợi người tiêu dùng 2023...',
        stem: 'Câu 3. Đọc đoạn thông tin sau: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Nhà nước đã có những chủ trương, chính sách phù hợp để bảo vệ quyền lợi người tiêu dùng.', isTrue: true },
          { label: 'b. Vai trò của người tiêu dùng trong các mối quan hệ giao dịch, mua bán ngày càng được nâng cao.', isTrue: true },
          { label: 'c. Quyền lợi của người tiêu dùng và pháp luật bảo vệ quyền lợi của người tiêu dùng chưa được chú ý.', isTrue: false },
          { label: 'd. Người tiêu dùng được đảm bảo an toàn về tính mạng, sức khỏe.', isTrue: true }
        ]
      },
      {
        id: 'tf-b8-4',
        type: 'tf',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Văn hóa tiêu dùng là điều kiện tiên quyết cho việc ra quyết định về chính sách sản phẩm của doanh nghiệp. Đầu tiên, thông qua việc tìm hiểu tâm lý, thị hiếu, mong muốn, thói quen của người tiêu dùng, doanh nghiệp sẽ tìm ra được những sản phẩm còn thiếu, chưa được đáp ứng trên thị trường. Văn hóa tiêu dùng tác động đến một số khía cạnh trong chính sách giá cả của doanh nghiệp. Một chính sách phân phối hợp lý sẽ giúp cho hoạt động của doanh nghiệp an toàn hơn... Văn hóa tiêu dùng chính là yếu tố cốt yếu giúp cho doanh nghiệp biết cách thức tạo ấn tượng và gây được thiện cảm với người tiêu dùng.',
        stem: 'Câu 4. Đọc đoạn thông tin sau: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Qua tình huống trên cho ta thấy, tiêu dùng là “đơn đặt hàng” của xã hội đối với sản xuất.', isTrue: true },
          { label: 'b. Văn hóa tiêu dùng không có ý nghĩa gì đối với sự hình thành các chính sách của doanh nghiệp.', isTrue: false },
          { label: 'c. Hoạt động tiêu dùng sẽ khó khăn hơn khi có chính sách phân phối hợp lý.', isTrue: false },
          { label: 'd. Văn hóa tiêu dùng sẽ tác động đến việc định giá sản phẩm.', isTrue: true }
        ]
      },
      {
        id: 'tf-b8-5',
        type: 'tf',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Chị M luôn chủ động trong việc lập kế hoạch chi tiêu, tiếp cận kỹ lưỡng thông tin về sản phẩm, lựa chọn hàng hóa phù hợp với gia đình và luôn chọn hàng hóa do Việt Nam sản xuất. Chồng chị M là anh A luôn chê chị là người chi tiêu quá chi ly trong khi gia đình mình thuộc diện khá giả. Anh A thì thích mua hàng ngoại nhập... Siêu thị B tổ chức hội chợ Hàng việt nam chất lượng cao... anh A bỗng cảm thấy bản thân cũng thích những sản phẩm này, vừa đẹp, vừa chất lượng, vừa có giá cả phải chăng nên anh đã cùng vợ mua sắm khá nhiều.',
        stem: 'Câu 5. Đọc đoạn thông tin sau: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Chị M là người tiêu dùng thông minh.', isTrue: true },
          { label: 'b. Anh A là người tiêu dùng có trách nhiệm.', isTrue: false },
          { label: 'c. Văn hóa tiêu dùng có thể làm thay đổi phong cách tiêu dùng của người dân.', isTrue: true },
          { label: 'd. Văn hóa tiêu dùng của chị M góp phần bảo vệ bản sắc văn hóa dân tộc.', isTrue: true }
        ]
      },
      {
        id: 'tf-b8-6',
        type: 'tf',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Những gian hàng ẩm thực Việt Nam trong những Festival quảng bá du lịch, văn hóa ẩm thực ở nước ngoài luôn thu hút đông đảo người bản xứ và quốc tế đến tìm hiểu và thưởng thức. Hai món ăn đường phố phổ biến ở Việt Nam là phở và bánh mỳ đã được đưa vào từ điển tiếng Anh - Oxford English Dictionary. Bún chả càng nổi tiếng hơn khi hình ảnh Tổng thống Hoa Kỳ Barack Obama đến ăn bún chả ở một quán nổi tiếng tại Thủ đô Hà Nội trong chuyến thăm Việt Nam năm 2016 được phát trên toàn thế giới.',
        stem: 'Câu 6. Đọc đoạn thông tin sau: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Tổ chức Festival không phải là biện pháp xây dựng văn hóa tiêu dùng.', isTrue: false },
          { label: 'b. Phở là món ăn nổi tiếng thu hút người tiêu dùng trong và ngoài nước, thể hiện văn hóa ẩm thực Việt Nam.', isTrue: true },
          { label: 'c. Món phở được Tổng thống Hoa Kỳ Barack Obama dùng khi sang thăm Việt Nam năm 2016.', isTrue: false },
          { label: 'd. Cùng với phở, món bánh mỳ đã được đưa vào từ điển tiếng Anh - Oxford English Dictionary.', isTrue: true }
        ]
      },
      {
        id: 'tf-b8-7',
        type: 'tf',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Trong lĩnh vực kinh tế ngày nay, văn hoá đã dần hình thành trong sản xuất và tiêu dùng, giá trị kinh tế song hành với ý nghĩa xã hội và giá trị nhân văn. Để xây dựng Văn hoá tiêu dùng hàng Việt Nam, chúng ta cần có một chiến lược cạnh tranh với các nước để giành ưu thế, trước hết ngay trên sân nhà của mình, bằng việc sản xuất các sản phẩm hàng hoá có chất lượng cao mang thương hiệu Việt Nam và một thái độ tiêu dùng tôn trọng, yêu mến hàng hoá Việt Nam của chính người tiêu dùng.',
        stem: 'Câu 7. Đọc đoạn thông tin sau: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Văn hóa tiêu dùng được hình thành từ những nét đẹp trong tập quán, thói quen tiêu dùng của cộng đồng.', isTrue: true },
          { label: 'b. Văn hóa tiêu dùng có vai trò quan trọng đối với sự phát triển kinh tế, văn hóa, xã hội.', isTrue: true },
          { label: 'c. Để xây dựng Văn hoá tiêu dùng hàng Việt Nam, chúng ta không cần có chiến lược, kế hoạch kỹ lưỡng.', isTrue: false },
          { label: 'd. Chính sách phát triển hàng hoá mang thương hiệu Việt Nam là một trong những chính sách quan trọng để xây dựng văn hóa tiêu dùng.', isTrue: true }
        ]
      },
      {
        id: 'tf-b8-8',
        type: 'tf',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Tiêu dùng không chỉ đơn thuần là việc mua sắm và sử dụng. Nó còn liên quan đến tầm ảnh hưởng của bạn đối với môi trường và xã hội. Tiêu dùng bền vững là một phong cách tiêu dùng ảnh hưởng đến giảm thiểu tác động xấu đến môi trường, hỗ trợ công bằng, và thúc đẩy sự phát triển bền vững. Tuy nhiên, các hoạt động tiêu dùng cũng có thể gây ra những tác động tiêu cực đến môi trường và sức khỏe con người.',
        stem: 'Câu 8. Đọc đoạn thông tin sau: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Hoạt động tiêu dùng của người dân sẽ không ảnh hưởng đến môi trường.', isTrue: false },
          { label: 'b. Tiêu dùng cũng có thể giúp tăng sản xuất và tạo việc làm cho nhiều người.', isTrue: true },
          { label: 'c. Tiêu dùng không thể góp phần thúc đẩy sự đổi mới kỹ thuật, cải tiến sản phẩm và dịch vụ.', isTrue: false },
          { label: 'd. Tiêu dùng có thể tác động đến thói quen và phong cách sống của người dân.', isTrue: true }
        ]
      },
      {
        id: 'tf-b8-9',
        type: 'tf',
        lesson: 'Bài 8 (CĐ6)',
        passage: 'Tiêu dùng bền vững là việc sử dụng sản phẩm, hàng hóa, dịch vụ đáp ứng mục đích tiêu dùng, sinh hoạt của cá nhân, gia đình, cơ quan, tổ chức hiệu quả, giảm thiểu các tác động tiêu cực về môi trường, kinh tế - xã hội. Người tiêu dùng cần tuân thủ điều kiện, hướng dẫn vận chuyển, bảo quản, sử dụng; thông tin kịp thời cho cơ quan nhà nước khi phát hiện sản phẩm không bảo đảm an toàn.',
        stem: 'Câu 9. Đọc đoạn thông tin sau: (Chỉ tích vào các ý ĐÚNG)',
        items: [
          { label: 'a. Khi tiêu dùng xanh, sạch, tiêu dùng có văn hóa là người dân đang hướng đến mục tiêu tiêu dùng bền vững.', isTrue: true },
          { label: 'b. Người tiêu dùng chỉ cần thực hiện đúng quy định của pháp luật không cần chú ý đến các chuẩn mực đạo đức.', isTrue: false },
          { label: 'c. Người tiêu dùng không cần có trách nhiệm thông tin đến cơ quan chức năng về những hàng hóa chất lượng kém.', isTrue: false },
          { label: 'd. Tuân thủ điều kiện, hướng dẫn vận chuyển, bảo quản, sử dụng sản phẩm, hàng hóa, dịch vụ là điều kiện cần và đủ để đảm bảo chất lượng hàng hóa khi tiêu dùng.', isTrue: false }
        ]
      }
    ];

    // Cấu hình nhóm bộ lọc
    const MCQ_LESSONS = ['Bài 2', 'Bài 4', 'Bài 5 (CĐ3)', 'Bài 7 (CĐ5)', 'Bài 8 (CĐ6)'];
    const TF_LESSONS = ['Bài 1', 'Bài 3', 'Bài 7 (CĐ5)', 'Bài 8 (CĐ6)'];

    // Trạng thái ứng dụng
    const state = {
      selectedMcqLessons: new Set(MCQ_LESSONS),
      selectedTfLessons: new Set(TF_LESSONS),
      questions: [],
      currentIndex: 0,
      answers: {}, // questionId -> { submitted: bool, isCorrect: bool, selectedOption?: number, checkedItems?: number[] }
      scoreCorrect: 0,
      scorePoints: 0,
      autoAdvance: true,
      autoAdvanceTimer: null
    };

    // Tham chiếu DOM
    const el = {
      toastBox: document.getElementById('toastBox'),
      setupScreen: document.getElementById('setupScreen'),
      quizScreen: document.getElementById('quizScreen'),
      resultScreen: document.getElementById('resultScreen'),
      totalFilteredCount: document.getElementById('totalFilteredCount'),
      filterMcqList: document.getElementById('filterMcqList'),
      filterTfList: document.getElementById('filterTfList'),
      summaryTotals: document.getElementById('summaryTotals'),
      lessonBreakdownGrid: document.getElementById('lessonBreakdownGrid'),
      optShuffleQuestions: document.getElementById('optShuffleQuestions'),
      optShuffleOptions: document.getElementById('optShuffleOptions'),
      optAutoAdvance: document.getElementById('optAutoAdvance'),
      optDelaySec: document.getElementById('optDelaySec'),
      btnToggleAutoAdvance: document.getElementById('btnToggleAutoAdvance'),
      autoAdvanceDot: document.getElementById('autoAdvanceDot'),
      autoAdvanceLabel: document.getElementById('autoAdvanceLabel'),
      btnHome: document.getElementById('btnHome'),
      btnStartQuiz: document.getElementById('btnStartQuiz'),
      btnSelectAllMcq: document.getElementById('btnSelectAllMcq'),
      btnSelectAllTf: document.getElementById('btnSelectAllTf'),
      qCounter: document.getElementById('qCounter'),
      qBadge: document.getElementById('qBadge'),
      scoreCorrect: document.getElementById('scoreCorrect'),
      scorePoints: document.getElementById('scorePoints'),
      progressBar: document.getElementById('progressBar'),
      passageBox: document.getElementById('passageBox'),
      questionStem: document.getElementById('questionStem'),
      mcqArea: document.getElementById('mcqArea'),
      tfArea: document.getElementById('tfArea'),
      tfItemsList: document.getElementById('tfItemsList'),
      btnSubmitTf: document.getElementById('btnSubmitTf'),
      feedbackBox: document.getElementById('feedbackBox'),
      btnPrevQ: document.getElementById('btnPrevQ'),
      btnSkipOrNext: document.getElementById('btnSkipOrNext'),
      finalCorrect: document.getElementById('finalCorrect'),
      finalTotal: document.getElementById('finalTotal'),
      finalPoints: document.getElementById('finalPoints'),
      btnRetry: document.getElementById('btnRetry'),
      btnBackSetup: document.getElementById('btnBackSetup')
    };

    function showToast(msg) {
      el.toastBox.textContent = msg;
      el.toastBox.classList.remove('hidden');
    }

    function hideToast() {
      el.toastBox.classList.add('hidden');
    }

    function clearAutoAdvanceTimer() {
      if (state.autoAdvanceTimer) {
        clearTimeout(state.autoAdvanceTimer);
        state.autoAdvanceTimer = null;
      }
    }

    function syncAutoAdvanceUI() {
      el.optAutoAdvance.checked = state.autoAdvance;
      if (state.autoAdvance) {
        el.btnToggleAutoAdvance.className = 'px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold border transition flex items-center gap-2 bg-emerald-500/15 border-emerald-400/40 text-emerald-300 hover:bg-emerald-500/25 cursor-pointer';
        el.autoAdvanceDot.className = 'w-2.5 h-2.5 rounded-full bg-emerald-400';
        el.autoAdvanceLabel.textContent = 'Tự động qua câu: BẬT';
      } else {
        el.btnToggleAutoAdvance.className = 'px-3 py-2 rounded-xl text-xs sm:text-sm font-semibold border transition flex items-center gap-2 bg-slate-800 border-slate-700 text-slate-300 hover:bg-slate-700 cursor-pointer';
        el.autoAdvanceDot.className = 'w-2.5 h-2.5 rounded-full bg-slate-500';
        el.autoAdvanceLabel.textContent = 'Tự động qua câu: TẮT';
        clearAutoAdvanceTimer();
      }
    }

    function shuffleArray(arr) {
      const copy = arr.slice();
      for (let i = copy.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [copy[i], copy[j]] = [copy[j], copy[i]];
      }
      return copy;
    }

    function getFilteredPool() {
      return QUESTION_BANK.filter((q) => {
        if (q.type === 'mcq') return state.selectedMcqLessons.has(q.lesson);
        if (q.type === 'tf') return state.selectedTfLessons.has(q.lesson);
        return false;
      });
    }

    function renderFilterChips() {
      const renderGroup = (container, lessons, selectedSet, accentClass, type) => {
        container.innerHTML = '';
        lessons.forEach((lesson) => {
          const active = selectedSet.has(lesson);
          const count = QUESTION_BANK.filter((q) => q.type === type && q.lesson === lesson).length;
          const btn = document.createElement('button');
          btn.type = 'button';
          btn.textContent = `${lesson} (${count})`;
          btn.className = active
            ? `px-3 py-1.5 rounded-lg text-xs font-bold border transition cursor-pointer ${accentClass}`
            : 'px-3 py-1.5 rounded-lg text-xs font-semibold border border-slate-700 bg-slate-900 text-slate-400 hover:text-slate-200 transition cursor-pointer';
          btn.addEventListener('click', () => {
            if (selectedSet.has(lesson)) {
              selectedSet.delete(lesson);
            } else {
              selectedSet.add(lesson);
            }
            renderFilterChips();
            updateFilteredCount();
          });
          container.appendChild(btn);
        });
      };

      renderGroup(el.filterMcqList, MCQ_LESSONS, state.selectedMcqLessons, 'bg-indigo-500/20 border-indigo-400/50 text-indigo-200', 'mcq');
      renderGroup(el.filterTfList, TF_LESSONS, state.selectedTfLessons, 'bg-fuchsia-500/20 border-fuchsia-400/50 text-fuchsia-200', 'tf');
    }

    function renderLessonBreakdown() {
      const allLessons = Array.from(new Set([...MCQ_LESSONS, ...TF_LESSONS]));
      const mcqTotal = QUESTION_BANK.filter((q) => q.type === 'mcq').length;
      const tfTotal = QUESTION_BANK.filter((q) => q.type === 'tf').length;
      const filtered = getFilteredPool();
      const filteredMcq = filtered.filter((q) => q.type === 'mcq').length;
      const filteredTf = filtered.filter((q) => q.type === 'tf').length;

      el.summaryTotals.textContent = `Đang chọn: ${filteredMcq} TN + ${filteredTf} Đ/S • Ngân hàng: ${mcqTotal} TN + ${tfTotal} Đ/S (${QUESTION_BANK.length} câu)`;

      el.lessonBreakdownGrid.innerHTML = '';
      allLessons.forEach((lesson) => {
        const mcqCount = QUESTION_BANK.filter((q) => q.type === 'mcq' && q.lesson === lesson).length;
        const tfCount = QUESTION_BANK.filter((q) => q.type === 'tf' && q.lesson === lesson).length;
        const total = mcqCount + tfCount;

        const mcqActive = MCQ_LESSONS.includes(lesson) && state.selectedMcqLessons.has(lesson);
        const tfActive = TF_LESSONS.includes(lesson) && state.selectedTfLessons.has(lesson);

        const card = document.createElement('div');
        card.className = 'flex items-center justify-between gap-2 px-3 py-2.5 rounded-xl bg-slate-900/90 border border-slate-800';
        card.innerHTML = `
          <div>
            <div class="font-bold text-slate-100">${lesson}</div>
            <div class="text-[11px] text-slate-400 mt-0.5">
              ${MCQ_LESSONS.includes(lesson) ? `<span class="${mcqActive ? 'text-indigo-300 font-semibold' : ''}">TN: ${mcqCount}</span>` : ''}
              ${MCQ_LESSONS.includes(lesson) && TF_LESSONS.includes(lesson) ? ' • ' : ''}
              ${TF_LESSONS.includes(lesson) ? `<span class="${tfActive ? 'text-fuchsia-300 font-semibold' : ''}">Đ/S: ${tfCount}</span>` : ''}
            </div>
          </div>
          <span class="px-2.5 py-1 rounded-lg bg-slate-950 border border-slate-700 font-extrabold text-white">${total} câu</span>
        `;
        el.lessonBreakdownGrid.appendChild(card);
      });
    }

    function updateFilteredCount() {
      el.totalFilteredCount.textContent = String(getFilteredPool().length);
      renderLessonBreakdown();
    }

    function showScreen(name) {
      el.setupScreen.classList.toggle('hidden', name !== 'setup');
      el.quizScreen.classList.toggle('hidden', name !== 'quiz');
      el.resultScreen.classList.toggle('hidden', name !== 'result');
    }

    function buildQuizSession() {
      clearAutoAdvanceTimer();
      hideToast();

      const pool = getFilteredPool();
      if (pool.length === 0) {
        showToast('Vui lòng chọn ít nhất một nhóm câu hỏi Trắc nghiệm hoặc Đúng/Sai.');
        return;
      }

      const shuffleQ = el.optShuffleQuestions.checked;
      const shuffleO = el.optShuffleOptions.checked;

      let session = pool.map((q) => {
        if (q.type === 'mcq') {
          const indexed = q.options.map((text, idx) => ({ text, isCorrect: idx === q.answerIndex }));
          const ordered = shuffleO ? shuffleArray(indexed) : indexed;
          return {
            ...q,
            runtimeOptions: ordered,
            runtimeCorrectIndex: ordered.findIndex((o) => o.isCorrect)
          };
        }
        return { ...q };
      });

      if (shuffleQ) {
        session = shuffleArray(session);
      }

      state.questions = session;
      state.currentIndex = 0;
      state.answers = {};
      state.scoreCorrect = 0;
      state.scorePoints = 0;

      showScreen('quiz');
      renderQuestion();
    }

    function recalculateScore() {
      let correct = 0;
      let points = 0;
      Object.values(state.answers).forEach((ans) => {
        if (ans && ans.submitted && ans.isCorrect) {
          correct += 1;
          points += 100;
        }
      });
      state.scoreCorrect = correct;
      state.scorePoints = points;
      el.scoreCorrect.textContent = String(correct);
      el.scorePoints.textContent = String(points);
    }

    function scheduleAutoAdvance() {
      clearAutoAdvanceTimer();
      if (!state.autoAdvance) return;
      const delay = Number(el.optDelaySec.value) || 1800;
      state.autoAdvanceTimer = setTimeout(() => {
        if (state.currentIndex < state.questions.length - 1) {
          state.currentIndex += 1;
          renderQuestion();
        } else {
          showResult();
        }
      }, delay);
    }

    function renderQuestion() {
      clearAutoAdvanceTimer();
      const q = state.questions[state.currentIndex];
      if (!q) return;

      const total = state.questions.length;
      const ans = state.answers[q.id];

      el.qCounter.textContent = `Câu ${state.currentIndex + 1} / ${total}`;
      el.qBadge.textContent = `${q.type === 'mcq' ? 'Trắc nghiệm' : 'Đúng/Sai'} • ${q.lesson}`;
      el.progressBar.style.width = `${Math.round(((state.currentIndex + 1) / total) * 100)}%`;

      if (q.passage) {
        el.passageBox.textContent = q.passage;
        el.passageBox.classList.remove('hidden');
      } else {
        el.passageBox.classList.add('hidden');
      }
      el.questionStem.textContent = q.stem;

      el.feedbackBox.classList.add('hidden');
      el.feedbackBox.innerHTML = '';

      if (q.type === 'mcq') {
        el.mcqArea.classList.remove('hidden');
        el.tfArea.classList.add('hidden');
        renderMcqOptions(q, ans);
      } else {
        el.mcqArea.classList.add('hidden');
        el.tfArea.classList.remove('hidden');
        renderTfItems(q, ans);
      }

      el.btnPrevQ.disabled = state.currentIndex === 0;
      el.btnSkipOrNext.textContent = state.currentIndex === total - 1 ? 'Xem kết quả ✓' : 'Câu tiếp theo →';
      recalculateScore();
    }

    function renderMcqOptions(q, ans) {
      el.mcqArea.innerHTML = '';
      const locked = Boolean(ans && ans.submitted);

      q.runtimeOptions.forEach((opt, idx) => {
        const btn = document.createElement('button');
        btn.type = 'button';
        btn.disabled = locked;

        let style = 'p-4 rounded-xl text-left text-sm sm:text-base font-medium border transition ';
        if (!locked) {
          style += 'bg-slate-950/70 border-slate-700 hover:border-indigo-400 hover:bg-indigo-500/10 text-slate-100 cursor-pointer';
        } else if (idx === q.runtimeCorrectIndex) {
          style += 'bg-emerald-500/20 border-emerald-400 text-emerald-200 font-bold';
        } else if (ans.selectedOption === idx) {
          style += 'bg-rose-500/20 border-rose-400 text-rose-200 line-through';
        } else {
          style += 'bg-slate-950/40 border-slate-800 text-slate-400 opacity-70';
        }

        btn.className = style;
        btn.textContent = opt.text;
        btn.addEventListener('click', () => {
          if (locked) return;
          const isCorrect = idx === q.runtimeCorrectIndex;
          state.answers[q.id] = { submitted: true, isCorrect, selectedOption: idx };
          recalculateScore();
          renderQuestion();
          showFeedback(
            isCorrect,
            isCorrect
              ? 'Chính xác!'
              : `Chưa đúng. Đáp án đúng là: ${q.runtimeOptions[q.runtimeCorrectIndex].text}`
          );
          scheduleAutoAdvance();
        });
        el.mcqArea.appendChild(btn);
      });

      if (locked) {
        showFeedback(
          ans.isCorrect,
          ans.isCorrect
            ? 'Chính xác!'
            : `Chưa đúng. Đáp án đúng là: ${q.runtimeOptions[q.runtimeCorrectIndex].text}`
        );
      }
    }

    function renderTfItems(q, ans) {
      el.tfItemsList.innerHTML = '';
      const locked = Boolean(ans && ans.submitted);
      const selectedSet = new Set(ans && Array.isArray(ans.checkedItems) ? ans.checkedItems : []);

      el.btnSubmitTf.disabled = locked;
      el.btnSubmitTf.classList.toggle('opacity-50', locked);

      q.items.forEach((item, idx) => {
        const row = document.createElement('label');
        row.className = `flex items-start gap-3 p-3.5 rounded-xl border transition ${
          locked ? 'cursor-default' : 'cursor-pointer hover:border-fuchsia-400/60'
        } ${
          locked
            ? item.isTrue
              ? 'bg-emerald-500/15 border-emerald-400/60 text-emerald-100'
              : 'bg-slate-950/50 border-slate-800 text-slate-400'
            : selectedSet.has(idx)
              ? 'bg-fuchsia-500/15 border-fuchsia-400 text-white'
              : 'bg-slate-950/70 border-slate-800 text-slate-200'
        }`;

        const cb = document.createElement('input');
        cb.type = 'checkbox';
        cb.disabled = locked;
        cb.checked = selectedSet.has(idx);
        cb.className = 'mt-1 w-5 h-5 accent-emerald-500 shrink-0';
        cb.addEventListener('change', () => {
          if (locked) return;
          if (cb.checked) selectedSet.add(idx);
          else selectedSet.delete(idx);
          state.answers[q.id] = { submitted: false, isCorrect: false, checkedItems: Array.from(selectedSet) };
          renderTfItems(q, state.answers[q.id]);
        });

        const textWrap = document.createElement('div');
        textWrap.className = 'flex-1 text-sm leading-relaxed';
        textWrap.textContent = item.label;

        if (locked) {
          const badge = document.createElement('span');
          badge.className = `ml-2 inline-flex px-2 py-0.5 rounded text-xs font-bold ${
            item.isTrue ? 'bg-emerald-500/30 text-emerald-200' : 'bg-slate-800 text-slate-400'
          }`;
          badge.textContent = item.isTrue ? 'ĐÚNG (cần tích)' : 'SAI (không tích)';
          textWrap.appendChild(badge);
        }

        row.appendChild(cb);
        row.appendChild(textWrap);
        el.tfItemsList.appendChild(row);
      });

      if (locked) {
        const trueLabels = q.items
          .map((it, i) => (it.isTrue ? it.label.split('.')[0] : null))
          .filter(Boolean);
        showFeedback(
          ans.isCorrect,
          ans.isCorrect
            ? `Chính xác! Các ý Đúng đã tích: ${trueLabels.join(', ') || 'Không có'}.`
            : `Chưa khớp hoàn toàn. Các ý ĐÚNG cần tích là: ${trueLabels.join(', ') || 'Không có'} (các ý Sai không cần tích).`
        );
      }
    }

    function showFeedback(isCorrect, message) {
      el.feedbackBox.classList.remove('hidden');
      el.feedbackBox.className = `rounded-xl p-4 border text-sm font-medium ${
        isCorrect
          ? 'bg-emerald-500/15 border-emerald-400/40 text-emerald-200'
          : 'bg-rose-500/15 border-rose-400/40 text-rose-200'
      }`;
      el.feedbackBox.textContent = message;
    }

    function submitCurrentTf() {
      const q = state.questions[state.currentIndex];
      if (!q || q.type !== 'tf') return;

      const currentAns = state.answers[q.id];
      if (currentAns && currentAns.submitted) return;

      const checked = new Set(currentAns && Array.isArray(currentAns.checkedItems) ? currentAns.checkedItems : []);
      const expected = new Set(q.items.map((it, idx) => (it.isTrue ? idx : -1)).filter((idx) => idx >= 0));

      const isCorrect =
        checked.size === expected.size && Array.from(expected).every((idx) => checked.has(idx));

      state.answers[q.id] = {
        submitted: true,
        isCorrect,
        checkedItems: Array.from(checked)
      };

      recalculateScore();
      renderQuestion();
      scheduleAutoAdvance();
    }

    function showResult() {
      clearAutoAdvanceTimer();
      recalculateScore();
      el.finalCorrect.textContent = String(state.scoreCorrect);
      el.finalTotal.textContent = String(state.questions.length);
      el.finalPoints.textContent = String(state.scorePoints);
      showScreen('result');
    }

    // Gắn sự kiện
    el.btnToggleAutoAdvance.addEventListener('click', () => {
      state.autoAdvance = !state.autoAdvance;
      syncAutoAdvanceUI();
    });

    el.optAutoAdvance.addEventListener('change', () => {
      state.autoAdvance = el.optAutoAdvance.checked;
      syncAutoAdvanceUI();
    });

    el.btnHome.addEventListener('click', () => {
      clearAutoAdvanceTimer();
      showScreen('setup');
    });

    el.btnStartQuiz.addEventListener('click', buildQuizSession);
    el.btnRetry.addEventListener('click', buildQuizSession);
    el.btnBackSetup.addEventListener('click', () => {
      clearAutoAdvanceTimer();
      showScreen('setup');
    });

    el.btnSelectAllMcq.addEventListener('click', () => {
      state.selectedMcqLessons = new Set(MCQ_LESSONS);
      renderFilterChips();
      updateFilteredCount();
    });

    el.btnSelectAllTf.addEventListener('click', () => {
      state.selectedTfLessons = new Set(TF_LESSONS);
      renderFilterChips();
      updateFilteredCount();
    });

    el.btnSubmitTf.addEventListener('click', submitCurrentTf);

    el.btnPrevQ.addEventListener('click', () => {
      clearAutoAdvanceTimer();
      if (state.currentIndex > 0) {
        state.currentIndex -= 1;
        renderQuestion();
      }
    });

    el.btnSkipOrNext.addEventListener('click', () => {
      clearAutoAdvanceTimer();
      if (state.currentIndex < state.questions.length - 1) {
        state.currentIndex += 1;
        renderQuestion();
      } else {
        showResult();
      }
    });

    // Khởi tạo
    syncAutoAdvanceUI();
    renderFilterChips();
    updateFilteredCount();
  </script>
</body>
</html>