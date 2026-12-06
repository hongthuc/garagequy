<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Garage Quý Đà Nẵng - Sửa Chữa & Bảo Dưỡng Ô Tô Chuyên Nghiệp | garagequy.com</title>
  <meta name="description" content="Garage Quý tại Đà Nẵng chuyên bảo dưỡng định kỳ, sửa chữa động cơ hộp số, gầm lái phanh, điện điện lạnh ô tô và cứu hộ ô tô 24/7 uy tín, minh bạch giá." />

  <!-- Meta Open Graph & Thumbnail Logo khi chia sẻ đường link website -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="Garage Quý - garagequy.com" />
  <meta property="og:title" content="Garage Quý Đà Nẵng - Sửa Chữa & Bảo Dưỡng Ô Tô Chuyên Nghiệp" />
  <meta property="og:description" content="Trung tâm bảo dưỡng định kỳ, sửa chữa máy gầm điện lạnh và cứu hộ ô tô 24/7 uy tín hàng đầu tại Đà Nẵng." />
  <meta property="og:url" content="https://garagequy.com/" />
  <meta property="og:image" content="https://garagequy.com/wp-content/uploads/logo-garage-quy-thumbnail.png" />
  <meta property="og:image:width" content="1200" />
  <meta property="og:image:height" content="630" />
  <meta property="og:image:alt" content="Logo Garage Quý Đà Nẵng" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Garage Quý Đà Nẵng | garagequy.com" />
  <meta name="twitter:description" content="Sửa chữa, bảo dưỡng ô tô định kỳ & cứu hộ 24/7 tại Đà Nẵng." />
  <meta name="twitter:image" content="https://garagequy.com/wp-content/uploads/logo-garage-quy-thumbnail.png" />

  <!-- Google Fonts: Inter hỗ trợ tiếng Việt sắc nét -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Cấu hình bảng màu theo màu Logo Garage Quý (Đỏ kỹ thuật #C4161C & Xanh Navy #141E30) -->
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              red: '#C4161C',
              redDark: '#9B1116',
              navy: '#141E30',
              navyLight: '#1E2D47',
              slate: '#475569',
              light: '#F8FAFC',
            },
          },
        },
      },
    };
  </script>

  <style>
    /* Thiết lập chống tràn viền ngang và căn chuẩn 100% khung hình */
    *, *::before, *::after {
      box-sizing: border-box;
    }

    html {
      scroll-behavior: smooth;
      max-width: 100%;
      overflow-x: hidden;
    }

    body {
      margin: 0;
      padding: 0;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      color: #141E30;
      background-color: #ffffff;
      -webkit-font-smoothing: antialiased;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% màn hình máy tính, căn giữa chuẩn Flatsome */
    .flatsome-container {
      width: 100%;
      margin-left: auto;
      margin-right: auto;
      padding-left: 10px;
      padding-right: 10px;
    }

    @media (min-width: 1024px) {
      .flatsome-container {
        width: 98%;
        max-width: 98%;
        padding-left: 12px;
        padding-right: 12px;
      }
    }

    /* Quy tắc kích thước Banner tự trượt: Điện thoại 300x250px, Máy tính tỷ lệ 1920x1000px */
    .hero-banner-shell {
      width: 300px;
      height: 250px;
      max-width: 100%;
      margin-left: auto;
      margin-right: auto;
      position: relative;
      overflow: hidden;
      border-radius: 10px;
    }

    @media (min-width: 640px) {
      .hero-banner-shell {
        width: 100%;
        height: auto;
        aspect-ratio: 1920 / 1000;
        max-height: 760px;
        border-radius: 12px;
      }
    }

    @media (min-width: 1280px) {
      .hero-banner-shell {
        width: 100%;
        height: auto;
        aspect-ratio: 1920 / 1000;
        max-height: 1000px;
      }
    }

    /* Đảm bảo chữ danh mục trên máy tính luôn nằm gọn 1 hàng, không xuống dòng */
    .nav-single-line {
      white-space: nowrap;
    }

    /* Hiệu ứng dropdown chuẩn Flatsome */
    .has-dropdown:hover .dropdown-panel,
    .has-dropdown:focus-within .dropdown-panel {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }

    .dropdown-panel {
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes gentlePulse {
      0%, 100% {
        box-shadow: 0 0 0 0 rgba(196, 22, 28, 0.55);
      }
      50% {
        box-shadow: 0 0 0 10px rgba(196, 22, 28, 0);
      }
    }

    .pulse-hotline {
      animation: gentlePulse 2s infinite;
    }

    /* Ẩn thanh cuộn nhưng vẫn cho phép vuốt mượt trên mobile nếu cần */
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-white text-brand-navy">

  <!-- ==================== HEADER CHUẨN FLATSOME (KHÔNG CÓ NÚT GỌI NGAY, KHÔNG CÓ THANH UXBUILDER) ==================== -->
  <header class="sticky top-0 z-40 bg-white border-b border-slate-200 shadow-sm w-full">
    <!-- Hàng trên: Logo gọn nhỏ bên trái & Thanh tìm kiếm bên phải -->
    <div class="flatsome-container py-2 sm:py-2.5 flex items-center justify-between gap-2 sm:gap-4">
      <!-- Logo Garage Quý thiết kế chuyên nghiệp, gọn nhỏ -->
      <a href="#trang-chu" class="flex items-center gap-2 shrink-0 group focus:outline-none" aria-label="Trang chủ Garage Quý">
        <svg class="h-8 w-8 sm:h-9 sm:w-9 shrink-0" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Logo Garage Quý">
          <!-- Khung khiên bánh răng kỹ thuật màu Navy -->
          <rect x="4" y="4" width="56" height="56" rx="12" fill="#141E30" />
          <!-- Vòng bánh răng cắt góc đỏ kỹ thuật -->
          <path d="M32 11C20.4 11 11 20.4 11 32C11 43.6 20.4 53 32 53C38.5 53 44.3 50.1 48.2 45.4L43.2 41.2C40.5 44.5 36.5 46.6 32 46.6C23.9 46.6 17.4 40.1 17.4 32C17.4 23.9 23.9 17.4 32 17.4C37.9 17.4 43 20.9 45.3 26H52.1C49.5 17.3 41.5 11 32 11Z" fill="#C4161C" />
          <!-- Đường nét mui xe thể thao + chữ Q cách điệu -->
          <path d="M21 33.5C23.5 29.2 28.5 27.5 34.5 27.5C38.8 27.5 42.3 29.1 44.8 31.8H21V33.5Z" fill="#FFFFFF" />
          <!-- Chân chữ Q dạng cờ lê mạnh mẽ -->
          <path d="M35 35.5L47.5 48L43.5 52L31 39.5L35 35.5Z" fill="#FFFFFF" />
          <circle cx="26.5" cy="36.5" r="2.6" fill="#C4161C" />
          <circle cx="42" cy="36.5" r="2.6" fill="#FFFFFF" />
        </svg>
        <div class="leading-none">
          <div class="text-sm sm:text-base font-extrabold tracking-tight text-brand-navy">
            GARAGE <span class="text-brand-red">QUÝ</span>
          </div>
          <div class="text-[9.5px] sm:text-[10px] font-semibold tracking-wider text-slate-500 uppercase mt-0.5">
            garagequy.com • Đà Nẵng
          </div>
        </div>
      </a>

      <!-- Thanh tìm kiếm ở hàng trên -->
      <form id="headerSearchForm" class="flex-1 max-w-xs sm:max-w-md md:max-w-lg flex items-center justify-end" role="search">
        <div class="relative w-full">
          <input
            id="siteSearchInput"
            type="text"
            placeholder="Tìm dịch vụ, bảo dưỡng, cứu hộ..."
            class="w-full pl-3 pr-9 py-1.5 sm:py-2 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-lg focus:outline-none focus:border-brand-red focus:bg-white transition"
          />
          <button
            type="submit"
            aria-label="Tìm kiếm"
            class="absolute right-1 top-1/2 -translate-y-1/2 w-7 h-7 flex items-center justify-center rounded-md bg-brand-red text-white hover:bg-brand-redDark transition"
          >
            <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.3" viewBox="0 0 24 24">
              <circle cx="11" cy="11" r="7" />
              <path stroke-linecap="round" d="M20 20l-3.5-3.5" />
            </svg>
          </button>
        </div>
      </form>

      <!-- Nút mở menu trên điện thoại -->
      <button
        id="mobileMenuBtn"
        type="button"
        aria-label="Mở danh mục trang web"
        class="lg:hidden p-2 rounded-lg border border-slate-200 text-brand-navy hover:bg-slate-100 shrink-0"
      >
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M4 6h16M4 12h16M4 18h16" />
        </svg>
      </button>
    </div>

    <!-- Hàng dưới trên máy tính: Thanh danh mục viết liền trên 1 hàng, chữ nhỏ gọn, không xuống dòng -->
    <nav class="hidden lg:block bg-brand-navy text-white border-t border-brand-navyLight" aria-label="Danh mục chính">
      <div class="flatsome-container flex items-center justify-center">
        <ul class="flex items-center flex-wrap justify-center gap-x-1 xl:gap-x-3 py-1">
          <li>
            <a href="#trang-chu" class="nav-single-line block px-3 py-2 text-[13px] font-semibold uppercase tracking-wide hover:text-brand-red transition">
              Trang chủ
            </a>
          </li>
          <li>
            <a href="#gioi-thieu" class="nav-single-line block px-3 py-2 text-[13px] font-semibold uppercase tracking-wide hover:text-brand-red transition">
              Giới thiệu
            </a>
          </li>
          <li class="relative has-dropdown">
            <a href="#dich-vu" class="nav-single-line flex items-center gap-1 px-3 py-2 text-[13px] font-semibold uppercase tracking-wide hover:text-brand-red transition">
              <span>Dịch vụ sửa chữa</span>
              <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <!-- Menu xổ xuống 5 nhóm dịch vụ -->
            <div class="dropdown-panel absolute left-0 top-full w-72 bg-white text-brand-navy rounded-b-lg shadow-xl border border-slate-200 py-1.5 z-50">
              <a href="#dv-bao-duong" class="block px-4 py-2 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100">
                Bảo dưỡng định kỳ
              </a>
              <a href="#dv-dong-co" class="block px-4 py-2 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100">
                Sửa chữa Động cơ – Hộp số
              </a>
              <a href="#dv-gam-lai-phanh" class="block px-4 py-2 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100">
                Sửa chữa Hệ thống Gầm – Lái – Phanh
              </a>
              <a href="#dv-dien-lanh" class="block px-4 py-2 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red border-b border-slate-100">
                Điện – Điện lạnh ô tô
              </a>
              <a href="#dv-cuu-ho" class="block px-4 py-2 text-[13px] font-medium hover:bg-slate-50 hover:text-brand-red">
                Cứu hộ ô tô 24/7
              </a>
            </div>
          </li>
          <li>
            <a href="#bang-gia" class="nav-single-line block px-3 py-2 text-[13px] font-semibold uppercase tracking-wide hover:text-brand-red transition">
              Bảng giá
            </a>
          </li>
          <li>
            <a href="#tin-tuc" class="nav-single-line block px-3 py-2 text-[13px] font-semibold uppercase tracking-wide hover:text-brand-red transition">
              Tin tức
            </a>
          </li>
          <li>
            <a href="#lien-he" class="nav-single-line block px-3 py-2 text-[13px] font-semibold uppercase tracking-wide hover:text-brand-red transition">
              Liên hệ
            </a>
          </li>
        </ul>
      </div>
    </nav>

    <!-- Menu trượt gọn đẹp cho Điện thoại -->
    <div id="mobileMenuPanel" class="hidden lg:hidden bg-white border-t border-slate-200 shadow-lg">
      <div class="flatsome-container py-2">
        <ul class="divide-y divide-slate-100 text-sm font-semibold text-brand-navy">
          <li><a href="#trang-chu" class="mobile-nav-link block py-2.5 px-2 hover:text-brand-red">Trang chủ</a></li>
          <li><a href="#gioi-thieu" class="mobile-nav-link block py-2.5 px-2 hover:text-brand-red">Giới thiệu</a></li>
          <li>
            <button id="mobileServiceToggle" type="button" class="w-full flex items-center justify-between py-2.5 px-2 text-left hover:text-brand-red">
              <span>Dịch vụ sửa chữa</span>
              <svg id="mobileServiceArrow" class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19 9l-7 7-7-7" />
              </svg>
            </button>
            <ul id="mobileServiceSub" class="hidden pl-4 pb-2 space-y-1.5 text-xs font-medium text-slate-600">
              <li><a href="#dv-bao-duong" class="mobile-nav-link block py-1 hover:text-brand-red">• Bảo dưỡng định kỳ</a></li>
              <li><a href="#dv-dong-co" class="mobile-nav-link block py-1 hover:text-brand-red">• Sửa chữa Động cơ – Hộp số</a></li>
              <li><a href="#dv-gam-lai-phanh" class="mobile-nav-link block py-1 hover:text-brand-red">• Sửa chữa Hệ thống Gầm – Lái – Phanh</a></li>
              <li><a href="#dv-dien-lanh" class="mobile-nav-link block py-1 hover:text-brand-red">• Điện – Điện lạnh ô tô</a></li>
              <li><a href="#dv-cuu-ho" class="mobile-nav-link block py-1 hover:text-brand-red">• Cứu hộ ô tô 24/7</a></li>
            </ul>
          </li>
          <li><a href="#bang-gia" class="mobile-nav-link block py-2.5 px-2 hover:text-brand-red">Bảng giá</a></li>
          <li><a href="#tin-tuc" class="mobile-nav-link block py-2.5 px-2 hover:text-brand-red">Tin tức</a></li>
          <li><a href="#lien-he" class="mobile-nav-link block py-2.5 px-2 hover:text-brand-red">Liên hệ</a></li>
        </ul>
      </div>
    </div>

    <!-- Kết quả tìm kiếm nhanh (chỉ hiện khi người dùng tìm kiếm) -->
    <div id="searchResultBox" class="hidden bg-slate-50 border-t border-slate-200">
      <div class="flatsome-container py-3">
        <div class="flex items-center justify-between mb-2">
          <p id="searchResultTitle" class="text-xs sm:text-sm font-semibold text-brand-navy"></p>
          <button id="closeSearchBtn" type="button" class="text-xs font-semibold text-brand-red hover:underline">Đóng</button>
        </div>
        <div id="searchResultList" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-2"></div>
      </div>
    </div>
  </header>

  <main id="trang-chu" class="w-full">

    <!-- ==================== SECTION 1: 2 BANNER TỰ TRƯỢT CHUYÊN NGHIỆP (PC 1920x1000 / MOBILE 300x250) ==================== -->
    <section class="w-full bg-slate-100 py-3 sm:py-4">
      <div class="flatsome-container">
        <div id="heroBanner" class="hero-banner-shell shadow-md bg-brand-navy">
          <!-- Track chứa 2 slide kích thước bằng nhau tuyệt đối -->
          <div id="bannerTrack" class="flex w-full h-full transition-transform duration-700 ease-out">

            <!-- BANNER 1 -->
            <div class="w-full h-full shrink-0 relative overflow-hidden">
              <img
                src="https://drive.google.com/thumbnail?id=1jExzF72wBtUtRnMLuPbChR_xIO2amiqy&sz=w1920"
                data-drive-id="1jExzF72wBtUtRnMLuPbChR_xIO2amiqy"
                alt="Garage Quý Đà Nẵng - Sửa chữa & Bảo dưỡng ô tô chuyên nghiệp"
                class="drive-img w-full h-full object-cover object-center"
              />
              <!-- Lớp phủ tối tạo độ tương phản chữ sắc nét -->
              <div class="absolute inset-0 bg-gradient-to-r from-[#141E30]/90 via-[#141E30]/75 to-[#141E30]/45"></div>
              <!-- Vùng an toàn cho chữ: cách xa viền ảnh banner trên cả Mobile 300x250 và PC 1920x1000 -->
              <div class="absolute inset-0 flex flex-col justify-center items-start px-7 py-6 sm:px-14 sm:py-10 lg:px-24 lg:py-16">
                <div class="max-w-full sm:max-w-xl lg:max-w-3xl">
                  <p class="text-[10px] sm:text-xs lg:text-sm font-bold uppercase tracking-widest text-red-400 mb-1.5 sm:mb-3">
                    GARAGE QUÝ • ĐÀ NẴNG
                  </p>
                  <h1 class="text-[15px] leading-snug sm:text-2xl md:text-3xl lg:text-5xl font-extrabold text-white mb-2 sm:mb-4">
                    SỬA CHỮA &amp; BẢO DƯỠNG Ô TÔ CHUYÊN NGHIỆP
                  </h1>
                  <p class="text-[11px] leading-relaxed sm:text-sm lg:text-lg text-slate-200 mb-3 sm:mb-6">
                    Chẩn đoán đúng bệnh, báo giá minh bạch, phụ tùng chính hãng cùng đội ngũ kỹ thuật viên giàu kinh nghiệm tại Đà Nẵng.
                  </p>
                  <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                    <a href="#bao-gia-form" class="inline-block px-3 py-1.5 sm:px-5 sm:py-2.5 lg:px-6 lg:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-[11px] sm:text-xs lg:text-sm font-bold transition">
                      Đặt lịch &amp; Báo giá
                    </a>
                    <a href="#dich-vu" class="inline-block px-3 py-1.5 sm:px-5 sm:py-2.5 lg:px-6 lg:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-xs lg:text-sm font-semibold transition">
                      Xem dịch vụ
                    </a>
                  </div>
                </div>
              </div>
            </div>

            <!-- BANNER 2 -->
            <div class="w-full h-full shrink-0 relative overflow-hidden">
              <img
                src="https://drive.google.com/thumbnail?id=1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu&sz=w1920"
                data-drive-id="1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu"
                alt="Cứu hộ ô tô 24/7 và Đại tu Động cơ Hộp số tại Garage Quý Đà Nẵng"
                class="drive-img w-full h-full object-cover object-center"
              />
              <div class="absolute inset-0 bg-gradient-to-r from-[#141E30]/92 via-[#141E30]/75 to-[#C4161C]/35"></div>
              <!-- Vùng an toàn cho chữ: cách xa viền ảnh banner -->
              <div class="absolute inset-0 flex flex-col justify-center items-start px-7 py-6 sm:px-14 sm:py-10 lg:px-24 lg:py-16">
                <div class="max-w-full sm:max-w-xl lg:max-w-3xl">
                  <p class="text-[10px] sm:text-xs lg:text-sm font-bold uppercase tracking-widest text-red-400 mb-1.5 sm:mb-3">
                    HỖ TRỢ KHẨN CẤP 24/7 • GARAGEQUY.COM
                  </p>
                  <h2 class="text-[15px] leading-snug sm:text-2xl md:text-3xl lg:text-5xl font-extrabold text-white mb-2 sm:mb-4">
                    ĐỘNG CƠ – HỘP SỐ – GẦM ĐIỆN &amp; CỨU HỘ 24/7
                  </h2>
                  <p class="text-[11px] leading-relaxed sm:text-sm lg:text-lg text-slate-200 mb-3 sm:mb-6">
                    Trang bị máy đọc lỗi chuyên dụng, cầu nâng hiện đại. Có mặt nhanh chóng kích bình, thay lốp, cẩu kéo xe toàn TP. Đà Nẵng.
                  </p>
                  <div class="flex flex-wrap items-center gap-2 sm:gap-3">
                    <a href="#dv-cuu-ho" class="inline-block px-3 py-1.5 sm:px-5 sm:py-2.5 lg:px-6 lg:py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-[11px] sm:text-xs lg:text-sm font-bold transition">
                      Dịch vụ cứu hộ 24/7
                    </a>
                    <a href="#bang-gia" class="inline-block px-3 py-1.5 sm:px-5 sm:py-2.5 lg:px-6 lg:py-3 rounded-lg bg-white/15 hover:bg-white/25 border border-white/40 text-white text-[11px] sm:text-xs lg:text-sm font-semibold transition">
                      Xem bảng giá
                    </a>
                  </div>
                </div>
              </div>
            </div>

          </div>

          <!-- Nút chuyển slide gọn nhẹ sát rìa, không che chữ -->
          <button id="prevSlideBtn" type="button" aria-label="Banner trước" class="absolute left-1.5 sm:left-3 top-1/2 -translate-y-1/2 w-6 h-6 sm:w-9 sm:h-9 rounded-full bg-black/45 hover:bg-brand-red text-white flex items-center justify-center transition">
            <svg class="w-3.5 h-3.5 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7" />
            </svg>
          </button>
          <button id="nextSlideBtn" type="button" aria-label="Banner tiếp theo" class="absolute right-1.5 sm:right-3 top-1/2 -translate-y-1/2 w-6 h-6 sm:w-9 sm:h-9 rounded-full bg-black/45 hover:bg-brand-red text-white flex items-center justify-center transition">
            <svg class="w-3.5 h-3.5 sm:w-5 sm:h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7" />
            </svg>
          </button>
        </div>

        <!-- Chấm chỉ báo đặt bên dưới banner giúp nội dung trong banner hoàn toàn thông thoáng -->
        <div class="flex items-center justify-center gap-2 mt-2.5">
          <button type="button" data-slide="0" aria-label="Xem banner 1" class="banner-dot w-7 h-2 rounded-full bg-brand-red transition-all"></button>
          <button type="button" data-slide="1" aria-label="Xem banner 2" class="banner-dot w-2.5 h-2 rounded-full bg-slate-300 hover:bg-slate-400 transition-all"></button>
        </div>
      </div>
    </section>

    <!-- ==================== SECTION 2: THANH DANH MỤC NHANH TRANG CHỦ (CHỮ NHỎ GỌN, KHÔNG XUỐNG DÒNG TÊN DANH MỤC) ==================== -->
    <section class="w-full bg-white border-b border-slate-200 py-3">
      <div class="flatsome-container">
        <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2">
          <button type="button" data-cat="all" class="cat-filter-btn nav-single-line px-3 py-1.5 rounded-lg text-[12px] sm:text-[13px] font-semibold bg-brand-red text-white transition">
            Tất cả dịch vụ
          </button>
          <button type="button" data-cat="bao-duong" class="cat-filter-btn nav-single-line px-3 py-1.5 rounded-lg text-[12px] sm:text-[13px] font-semibold bg-slate-100 text-brand-navy hover:bg-brand-navy hover:text-white transition">
            Bảo dưỡng định kỳ
          </button>
          <button type="button" data-cat="dong-co" class="cat-filter-btn nav-single-line px-3 py-1.5 rounded-lg text-[12px] sm:text-[13px] font-semibold bg-slate-100 text-brand-navy hover:bg-brand-navy hover:text-white transition">
            Động cơ – Hộp số
          </button>
          <button type="button" data-cat="gam-lai-phanh" class="cat-filter-btn nav-single-line px-3 py-1.5 rounded-lg text-[12px] sm:text-[13px] font-semibold bg-slate-100 text-brand-navy hover:bg-brand-navy hover:text-white transition">
            Gầm – Lái – Phanh
          </button>
          <button type="button" data-cat="dien-lanh" class="cat-filter-btn nav-single-line px-3 py-1.5 rounded-lg text-[12px] sm:text-[13px] font-semibold bg-slate-100 text-brand-navy hover:bg-brand-navy hover:text-white transition">
            Điện – Điện lạnh ô tô
          </button>
          <button type="button" data-cat="cuu-ho" class="cat-filter-btn nav-single-line px-3 py-1.5 rounded-lg text-[12px] sm:text-[13px] font-semibold bg-slate-100 text-brand-navy hover:bg-brand-navy hover:text-white transition">
            Cứu hộ ô tô 24/7
          </button>
        </div>
      </div>
    </section>

    <!-- ==================== SECTION 3: 4 GIÁ TRỊ CỐT LÕI (PHONG CÁCH OTOBAOKHOA / FLATSOME) ==================== -->
    <section class="w-full bg-slate-50 py-6 sm:py-8 border-b border-slate-200">
      <div class="flatsome-container">
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-4">
          <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex flex-col sm:flex-row items-start sm:items-center gap-2.5 sm:gap-3.5">
            <div class="w-10 h-10 rounded-lg bg-brand-red/10 text-brand-red flex items-center justify-center shrink-0">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4l3 3m6-3a9 9 0 11-18 0 9 9 0 0118 0z" />
              </svg>
            </div>
            <div>
              <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Cứu Hộ Ô Tô 24/7</h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Hỗ trợ nhanh toàn TP. Đà Nẵng</p>
            </div>
          </div>

          <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex flex-col sm:flex-row items-start sm:items-center gap-2.5 sm:gap-3.5">
            <div class="w-10 h-10 rounded-lg bg-brand-navy/10 text-brand-navy flex items-center justify-center shrink-0">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z" />
              </svg>
            </div>
            <div>
              <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Bảo Hành Chu Đáo</h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Phụ tùng chuẩn, xuất xứ rõ ràng</p>
            </div>
          </div>

          <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex flex-col sm:flex-row items-start sm:items-center gap-2.5 sm:gap-3.5">
            <div class="w-10 h-10 rounded-lg bg-brand-red/10 text-brand-red flex items-center justify-center shrink-0">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
                <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
              </svg>
            </div>
            <div>
              <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Kỹ Thuật Viên Giỏi</h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Kinh nghiệm đa dòng xe châu Á &amp; Âu</p>
            </div>
          </div>

          <div class="bg-white rounded-xl p-3.5 sm:p-5 border border-slate-200 flex flex-col sm:flex-row items-start sm:items-center gap-2.5 sm:gap-3.5">
            <div class="w-10 h-10 rounded-lg bg-brand-navy/10 text-brand-navy flex items-center justify-center shrink-0">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2m-3 7h3m-3 4h3m-6-4h.01M9 16h.01" />
              </svg>
            </div>
            <div>
              <h3 class="text-xs sm:text-sm font-bold text-brand-navy">Minh Bạch Giá Cả</h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-0.5">Báo giá chi tiết trước khi sửa</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== SECTION 4: DỊCH VỤ SỬA CHỮA CHÍNH (2 CỘT TRÊN ĐIỆN THOẠI, TÊN ĐẦY ĐỦ KHÔNG THIẾU CHỮ) ==================== -->
    <section id="dich-vu" class="w-full bg-white py-10 sm:py-14">
      <div class="flatsome-container">
        <div class="text-center max-w-2xl mx-auto mb-7 sm:mb-10">
          <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy uppercase tracking-tight">
            Dịch Vụ Sửa Chữa Ô Tô Tại Garage Quý
          </h2>
          <div class="w-16 h-1 bg-brand-red mx-auto mt-2.5 rounded-full"></div>
          <p class="text-xs sm:text-sm text-slate-600 mt-3">
            Quy trình kiểm tra bài bản, đầy đủ máy đọc lỗi chuyên hãng và hệ thống cầu nâng tiêu chuẩn phục vụ mọi dòng xe du lịch tại Đà Nẵng.
          </p>
        </div>

        <!-- Lưới dịch vụ: 2 cột trên điện thoại, 3 cột tablet, 5 cột desktop -->
        <div id="serviceCardsGrid" class="grid grid-cols-2 md:grid-cols-3 xl:grid-cols-5 gap-3 sm:gap-5">

          <!-- 1. Bảo dưỡng định kỳ -->
          <article id="dv-bao-duong" data-category="bao-duong" class="service-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
              <img
                src="https://drive.google.com/thumbnail?id=1a3CRD0OD18IqYnifu1aszKoBytwDypd0&sz=w900"
                data-drive-id="1a3CRD0OD18IqYnifu1aszKoBytwDypd0"
                alt="Bảo dưỡng định kỳ ô tô tại Garage Quý"
                class="drive-img w-full h-full object-cover hover:scale-105 transition duration-300"
              />
            </div>
            <div class="p-3 sm:p-4 flex-1 flex flex-col">
              <h3 class="text-[13px] sm:text-[15px] font-bold text-brand-navy leading-snug break-words">
                Bảo dưỡng định kỳ
              </h3>
              <p class="text-[11.5px] sm:text-xs text-slate-600 leading-relaxed mt-1.5 flex-1">
                Thay nhớt, lọc nhớt, lọc gió, bảo dưỡng theo cấp (5.000km, 10.000km, 40.000km...) giúp xe vận hành bền bỉ.
              </p>
              <a href="#bao-gia-form" data-select-service="Bảo dưỡng định kỳ" class="service-quote-link mt-3 inline-block text-center w-full py-2 px-2 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-[11.5px] sm:text-xs font-semibold transition">
                Nhận báo giá
              </a>
            </div>
          </article>

          <!-- 2. Sửa chữa Động cơ – Hộp số -->
          <article id="dv-dong-co" data-category="dong-co" class="service-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
              <img
                src="https://drive.google.com/thumbnail?id=1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX&sz=w900"
                data-drive-id="1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX"
                alt="Sửa chữa Động cơ Hộp số ô tô tại Garage Quý"
                class="drive-img w-full h-full object-cover hover:scale-105 transition duration-300"
              />
            </div>
            <div class="p-3 sm:p-4 flex-1 flex flex-col">
              <h3 class="text-[13px] sm:text-[15px] font-bold text-brand-navy leading-snug break-words">
                Sửa chữa Động cơ – Hộp số
              </h3>
              <p class="text-[11.5px] sm:text-xs text-slate-600 leading-relaxed mt-1.5 flex-1">
                Đại tu máy, sửa chữa hộp số tự động/số sàn, xử lý chảy nhớt, máy yếu, rung giật và hao xăng.
              </p>
              <a href="#bao-gia-form" data-select-service="Sửa chữa Động cơ – Hộp số" class="service-quote-link mt-3 inline-block text-center w-full py-2 px-2 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-[11.5px] sm:text-xs font-semibold transition">
                Nhận báo giá
              </a>
            </div>
          </article>

          <!-- 3. Sửa chữa Hệ thống Gầm – Lái – Phanh -->
          <article id="dv-gam-lai-phanh" data-category="gam-lai-phanh" class="service-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
              <img
                src="https://drive.google.com/thumbnail?id=1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0&sz=w900"
                data-drive-id="1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0"
                alt="Sửa chữa Hệ thống Gầm Lái Phanh ô tô"
                class="drive-img w-full h-full object-cover hover:scale-105 transition duration-300"
              />
            </div>
            <div class="p-3 sm:p-4 flex-1 flex flex-col">
              <h3 class="text-[13px] sm:text-[15px] font-bold text-brand-navy leading-snug break-words">
                Sửa chữa Hệ thống Gầm – Lái – Phanh
              </h3>
              <p class="text-[11.5px] sm:text-xs text-slate-600 leading-relaxed mt-1.5 flex-1">
                Cân chỉnh thước lái, thay phuộc giảm xóc, bảo dưỡng hệ thống phanh (thắng), thay rô-tuyn chính xác.
              </p>
              <a href="#bao-gia-form" data-select-service="Sửa chữa Hệ thống Gầm – Lái – Phanh" class="service-quote-link mt-3 inline-block text-center w-full py-2 px-2 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-[11.5px] sm:text-xs font-semibold transition">
                Nhận báo giá
              </a>
            </div>
          </article>

          <!-- 4. Điện – Điện lạnh ô tô -->
          <article id="dv-dien-lanh" data-category="dien-lanh" class="service-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
              <img
                src="https://drive.google.com/thumbnail?id=1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ&sz=w900"
                data-drive-id="1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ"
                alt="Điện và Điện lạnh ô tô tại Garage Quý"
                class="drive-img w-full h-full object-cover hover:scale-105 transition duration-300"
              />
            </div>
            <div class="p-3 sm:p-4 flex-1 flex flex-col">
              <h3 class="text-[13px] sm:text-[15px] font-bold text-brand-navy leading-snug break-words">
                Điện – Điện lạnh ô tô
              </h3>
              <p class="text-[11.5px] sm:text-xs text-slate-600 leading-relaxed mt-1.5 flex-1">
                Sửa chữa hệ thống điều hòa (bơm gas, vệ sinh dàn lạnh), chẩn đoán lỗi bằng máy đọc lỗi chuyên dụng, sửa khởi động/máy phát.
              </p>
              <a href="#bao-gia-form" data-select-service="Điện – Điện lạnh ô tô" class="service-quote-link mt-3 inline-block text-center w-full py-2 px-2 rounded-lg bg-brand-navy hover:bg-brand-red text-white text-[11.5px] sm:text-xs font-semibold transition">
                Nhận báo giá
              </a>
            </div>
          </article>

          <!-- 5. Cứu hộ ô tô 24/7 -->
          <article id="dv-cuu-ho" data-category="cuu-ho" class="service-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col col-span-2 md:col-span-1">
            <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
              <img
                src="https://drive.google.com/thumbnail?id=1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514&sz=w900"
                data-drive-id="1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514"
                alt="Cứu hộ ô tô 24/7 Đà Nẵng"
                class="drive-img w-full h-full object-cover hover:scale-105 transition duration-300"
              />
            </div>
            <div class="p-3 sm:p-4 flex-1 flex flex-col">
              <h3 class="text-[13px] sm:text-[15px] font-bold text-brand-navy leading-snug break-words">
                Cứu hộ ô tô 24/7
              </h3>
              <p class="text-[11.5px] sm:text-xs text-slate-600 leading-relaxed mt-1.5 flex-1">
                Kích bình ắc quy tận nơi, thay lốp dự phòng, cẩu kéo xe gặp sự cố dọc đường về xưởng an toàn 24/7.
              </p>
              <a href="#bao-gia-form" data-select-service="Cứu hộ ô tô 24/7" class="service-quote-link mt-3 inline-block text-center w-full py-2 px-2 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-[11.5px] sm:text-xs font-semibold transition">
                Gọi hỗ trợ ngay
              </a>
            </div>
          </article>

        </div>
      </div>
    </section>

    <!-- ==================== SECTION 5: SẢN PHẨM & GÓI BẢO DƯỠNG PHỔ BIẾN (2 CỘT TRÊN MOBILE, KHÔNG TRÀN CHỮ) ==================== -->
    <section class="w-full bg-slate-50 py-10 sm:py-14 border-y border-slate-200">
      <div class="flatsome-container">
        <div class="text-center max-w-2xl mx-auto mb-7 sm:mb-10">
          <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy uppercase tracking-tight">
            Các Gói Bảo Dưỡng &amp; Hạng Mục Sửa Chữa Thực Tế
          </h2>
          <div class="w-16 h-1 bg-brand-red mx-auto mt-2.5 rounded-full"></div>
          <p class="text-xs sm:text-sm text-slate-600 mt-3">
            Lựa chọn đúng hạng mục phù hợp với số km và tình trạng vận hành thực tế của xe ô tô.
          </p>
        </div>

        <!-- 8 gói sản phẩm dịch vụ thực tế chia 2 cột trên điện thoại, 4 cột trên máy tính -->
        <div class="grid grid-cols-2 lg:grid-cols-4 gap-3 sm:gap-5">

          <div class="product-item bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col">
            <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
              <img src="https://drive.google.com/thumbnail?id=1a3CRD0OD18IqYnifu1aszKoBytwDypd0&sz=w800" data-drive-id="1a3CRD0OD18IqYnifu1aszKoBytwDypd0" alt="Gói bảo dưỡng định kỳ cấp 5.000km - 10.000km" class="drive-img w-full h-full object-cover" />
            </div>
            <div class="p-3 sm:p-4 flex-1 flex flex-col">
              <h3 class="text-[13px] sm:text-[14px] font-bold text-brand-navy leading-snug break-words">
                Gói Bảo Dưỡng Định Kỳ Cấp 5.000km – 10.000km
              </h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 flex-1">
                Thay nhớt động cơ tổng hợp, thay lọc nhớt, vệ sinh lọc gió động cơ &amp; lọc gió điều hòa.
              </p>
              <div class="mt-2.5 pt-2.5 border-t border-slate-100 flex items-center justify-between gap-1">
                <span class="text-xs sm:text-sm font-extrabold text-brand-red">Từ 750.000đ</span>
                <a href="#bao-gia-form" data-select-service="Bảo dưỡng định kỳ" class="service-quote-link text-[11px] sm:text-xs font-semibold text-brand-navy hover:text-brand-red">Đặt lịch &rarr;</a>
              </div>
            </div>
          </div>

          <div class="product-item bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col">
            <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
              <img src="https://drive.google.com/thumbnail?id=19FKSSFk_7mhto7FhTzZSajWCLP2X7oby&sz=w800" data-drive-id="19FKSSFk_7mhto7FhTzZSajWCLP2X7oby" alt="Gói bảo dưỡng lớn cấp 40.000km toàn diện" class="drive-img w-full h-full object-cover" />
            </div>
            <div class="p-3 sm:p-4 flex-1 flex flex-col">
              <h3 class="text-[13px] sm:text-[14px] font-bold text-brand-navy leading-snug break-words">
                Gói Bảo Dưỡng Lớn Cấp 40.000km Toàn Diện
              </h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 flex-1">
                Thay nhớt máy, dầu hộp số, dầu phanh, nước làm mát, lọc xăng, bugi và kiểm tra tổng thể gầm.
              </p>
              <div class="mt-2.5 pt-2.5 border-t border-slate-100 flex items-center justify-between gap-1">
                <span class="text-xs sm:text-sm font-extrabold text-brand-red">Từ 2.800.000đ</span>
                <a href="#bao-gia-form" data-select-service="Bảo dưỡng định kỳ" class="service-quote-link text-[11px] sm:text-xs font-semibold text-brand-navy hover:text-brand-red">Đặt lịch &rarr;</a>
              </div>
            </div>
          </div>

          <div class="product-item bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col">
            <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
              <img src="https://drive.google.com/thumbnail?id=1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX&sz=w800" data-drive-id="1bwA_RtcsGJ0VgVWxRtSeAhQ0HHiUpQtX" alt="Đại tu động cơ và xử lý rò rỉ nhớt máy" class="drive-img w-full h-full object-cover" />
            </div>
            <div class="p-3 sm:p-4 flex-1 flex flex-col">
              <h3 class="text-[13px] sm:text-[14px] font-bold text-brand-navy leading-snug break-words">
                Đại Tu Động Cơ &amp; Xử Lý Rò Rỉ Nhớt, Máy Yếu
              </h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 flex-1">
                Khắc phục hao nhớt, khói đen, máy rung giật, thay gioăng phớt động cơ chuẩn kỹ thuật.
              </p>
              <div class="mt-2.5 pt-2.5 border-t border-slate-100 flex items-center justify-between gap-1">
                <span class="text-xs sm:text-sm font-extrabold text-brand-red">Báo giá thực tế</span>
                <a href="#bao-gia-form" data-select-service="Sửa chữa Động cơ – Hộp số" class="service-quote-link text-[11px] sm:text-xs font-semibold text-brand-navy hover:text-brand-red">Đặt lịch &rarr;</a>
              </div>
            </div>
          </div>

          <div class="product-item bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col">
            <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
              <img src="https://drive.google.com/thumbnail?id=1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB&sz=w800" data-drive-id="1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB" alt="Sửa chữa hộp số tự động và hộp số sàn ô tô" class="drive-img w-full h-full object-cover" />
            </div>
            <div class="p-3 sm:p-4 flex-1 flex flex-col">
              <h3 class="text-[13px] sm:text-[14px] font-bold text-brand-navy leading-snug break-words">
                Sửa Chữa &amp; Thay Dầu Hộp Số Tự Động / Số Sàn
              </h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 flex-1">
                Xử lý hộp số sang số giật, trượt côn, trễ số và thay dầu hộp số tuần hoàn đúng chủng loại.
              </p>
              <div class="mt-2.5 pt-2.5 border-t border-slate-100 flex items-center justify-between gap-1">
                <span class="text-xs sm:text-sm font-extrabold text-brand-red">Từ 1.200.000đ</span>
                <a href="#bao-gia-form" data-select-service="Sửa chữa Động cơ – Hộp số" class="service-quote-link text-[11px] sm:text-xs font-semibold text-brand-navy hover:text-brand-red">Đặt lịch &rarr;</a>
              </div>
            </div>
          </div>

          <div class="product-item bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col">
            <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
              <img src="https://drive.google.com/thumbnail?id=1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0&sz=w800" data-drive-id="1AoLFE4393wmaqfoAvjz33WQyvPIuwKm0" alt="Cân chỉnh thước lái, thay phuộc và rô-tuyn gầm" class="drive-img w-full h-full object-cover" />
            </div>
            <div class="p-3 sm:p-4 flex-1 flex flex-col">
              <h3 class="text-[13px] sm:text-[14px] font-bold text-brand-navy leading-snug break-words">
                Cân Chỉnh Thước Lái, Thay Phuộc &amp; Rô-Tuyn Gầm
              </h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 flex-1">
                Khắc phục tiếng kêu lục cục gầm, xe lệch lái, thay cao su càng A và giảm xóc êm ái.
              </p>
              <div class="mt-2.5 pt-2.5 border-t border-slate-100 flex items-center justify-between gap-1">
                <span class="text-xs sm:text-sm font-extrabold text-brand-red">Từ 450.000đ</span>
                <a href="#bao-gia-form" data-select-service="Sửa chữa Hệ thống Gầm – Lái – Phanh" class="service-quote-link text-[11px] sm:text-xs font-semibold text-brand-navy hover:text-brand-red">Đặt lịch &rarr;</a>
              </div>
            </div>
          </div>

          <div class="product-item bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col">
            <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
              <img src="https://drive.google.com/thumbnail?id=1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r&sz=w800" data-drive-id="1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r" alt="Bảo dưỡng hệ thống phanh và thay má phanh ô tô" class="drive-img w-full h-full object-cover" />
            </div>
            <div class="p-3 sm:p-4 flex-1 flex flex-col">
              <h3 class="text-[13px] sm:text-[14px] font-bold text-brand-navy leading-snug break-words">
                Bảo Dưỡng Hệ Thống Phanh &amp; Thay Má Phanh
              </h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 flex-1">
                Vệ sinh cụm phanh 4 bánh, láng đĩa phanh, thay má phanh chính hãng đảm bảo an toàn tuyệt đối.
              </p>
              <div class="mt-2.5 pt-2.5 border-t border-slate-100 flex items-center justify-between gap-1">
                <span class="text-xs sm:text-sm font-extrabold text-brand-red">Từ 350.000đ</span>
                <a href="#bao-gia-form" data-select-service="Sửa chữa Hệ thống Gầm – Lái – Phanh" class="service-quote-link text-[11px] sm:text-xs font-semibold text-brand-navy hover:text-brand-red">Đặt lịch &rarr;</a>
              </div>
            </div>
          </div>

          <div class="product-item bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col">
            <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
              <img src="https://drive.google.com/thumbnail?id=1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ&sz=w800" data-drive-id="1O0lIIKE-xsv0omoPKIpISNm6YtLoQOOQ" alt="Vệ sinh dàn lạnh, bơm gas điều hòa và đọc lỗi ECU" class="drive-img w-full h-full object-cover" />
            </div>
            <div class="p-3 sm:p-4 flex-1 flex flex-col">
              <h3 class="text-[13px] sm:text-[14px] font-bold text-brand-navy leading-snug break-words">
                Vệ Sinh Dàn Lạnh, Bơm Gas Điều Hòa &amp; Đọc Lỗi ECU
              </h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 flex-1">
                Nội soi làm sạch dàn lạnh không cần tháo taplo, bổ sung gas lạnh chuẩn và xóa lỗi hộp đen.
              </p>
              <div class="mt-2.5 pt-2.5 border-t border-slate-100 flex items-center justify-between gap-1">
                <span class="text-xs sm:text-sm font-extrabold text-brand-red">Từ 450.000đ</span>
                <a href="#bao-gia-form" data-select-service="Điện – Điện lạnh ô tô" class="service-quote-link text-[11px] sm:text-xs font-semibold text-brand-navy hover:text-brand-red">Đặt lịch &rarr;</a>
              </div>
            </div>
          </div>

          <div class="product-item bg-white rounded-xl border border-slate-200 overflow-hidden flex flex-col">
            <div class="aspect-[4/3] w-full overflow-hidden bg-slate-100">
              <img src="https://drive.google.com/thumbnail?id=1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514&sz=w800" data-drive-id="1l8_Trlzl6Y02yqYKv9tCcwYt0gHNJ514" alt="Cứu hộ kích bình ắc quy và thay lốp dự phòng 24/7" class="drive-img w-full h-full object-cover" />
            </div>
            <div class="p-3 sm:p-4 flex-1 flex flex-col">
              <h3 class="text-[13px] sm:text-[14px] font-bold text-brand-navy leading-snug break-words">
                Cứu Hộ Kích Bình Ắc Quy, Thay Lốp &amp; Cẩu Kéo 24/7
              </h3>
              <p class="text-[11px] sm:text-xs text-slate-600 mt-1.5 flex-1">
                Hỗ trợ lưu động nhanh tại mọi tuyến đường Đà Nẵng, có thay bình ắc quy mới bảo hành chính hãng.
              </p>
              <div class="mt-2.5 pt-2.5 border-t border-slate-100 flex items-center justify-between gap-1">
                <span class="text-xs sm:text-sm font-extrabold text-brand-red">Từ 250.000đ</span>
                <a href="#bao-gia-form" data-select-service="Cứu hộ ô tô 24/7" class="service-quote-link text-[11px] sm:text-xs font-semibold text-brand-navy hover:text-brand-red">Gọi ngay &rarr;</a>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

    <!-- ==================== SECTION 6: GIỚI THIỆU GARAGE QUÝ ĐÀ NẴNG ==================== -->
    <section id="gioi-thieu" class="w-full bg-white py-10 sm:py-14">
      <div class="flatsome-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center">
          <div class="lg:col-span-6">
            <div class="rounded-xl overflow-hidden shadow-md border border-slate-200 aspect-[16/10] bg-slate-100">
              <img
                src="https://drive.google.com/thumbnail?id=1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY&sz=w1200"
                data-drive-id="1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY"
                alt="Xưởng sửa chữa thực tế Garage Quý Đà Nẵng"
                class="drive-img w-full h-full object-cover"
              />
            </div>
          </div>
          <div class="lg:col-span-6">
            <p class="text-xs font-bold uppercase tracking-wider text-brand-red mb-1.5">Về Garage Quý Đà Nẵng</p>
            <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy leading-tight">
              Địa Chỉ Sửa Chữa &amp; Bảo Dưỡng Ô Tô Tin Cậy Tại Đà Nẵng
            </h2>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mt-3.5">
              <strong>Garage Quý (garagequy.com)</strong> là xưởng dịch vụ sửa chữa và chăm sóc ô tô toàn diện tại Đà Nẵng. Với phương châm <strong>“Tận tâm – Minh bạch – Đúng bệnh – Đúng giá”</strong>, chúng tôi đầu tư đồng bộ hệ thống cầu nâng thủy lực, máy chẩn đoán lỗi điện tử OBD-II chuyên dụng cùng đội ngũ kỹ thuật viên tay nghề cao.
            </p>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mt-2.5">
              Mọi hạng mục từ bảo dưỡng định kỳ 5.000km – 40.000km, đại tu động cơ hộp số, sửa gầm lái phanh, điện lạnh đến cứu hộ 24/7 đều được kiểm tra trực tiếp cùng chủ xe, gửi báo giá chi tiết trước khi thực hiện và bảo hành chu đáo sau bàn giao.
            </p>
            <div class="grid grid-cols-3 gap-3 mt-5 pt-5 border-t border-slate-200">
              <div class="bg-slate-50 rounded-lg p-3 text-center border border-slate-200">
                <div class="text-lg sm:text-2xl font-extrabold text-brand-red">10+</div>
                <div class="text-[11px] sm:text-xs font-medium text-slate-600 mt-0.5">Năm kinh nghiệm</div>
              </div>
              <div class="bg-slate-50 rounded-lg p-3 text-center border border-slate-200">
                <div class="text-lg sm:text-2xl font-extrabold text-brand-navy">100%</div>
                <div class="text-[11px] sm:text-xs font-medium text-slate-600 mt-0.5">Phụ tùng chính hãng</div>
              </div>
              <div class="bg-slate-50 rounded-lg p-3 text-center border border-slate-200">
                <div class="text-lg sm:text-2xl font-extrabold text-brand-red">24/7</div>
                <div class="text-[11px] sm:text-xs font-medium text-slate-600 mt-0.5">Cứu hộ Đà Nẵng</div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== SECTION 7: BẢNG GIÁ DỊCH VỤ MINH BẠCH ==================== -->
    <section id="bang-gia" class="w-full bg-slate-50 py-10 sm:py-14 border-y border-slate-200">
      <div class="flatsome-container">
        <div class="text-center max-w-2xl mx-auto mb-7 sm:mb-10">
          <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy uppercase tracking-tight">
            Bảng Giá Dịch Vụ Tham Khảo
          </h2>
          <div class="w-16 h-1 bg-brand-red mx-auto mt-2.5 rounded-full"></div>
          <p class="text-xs sm:text-sm text-slate-600 mt-3">
            Giá dịch vụ công khai, rõ ràng. Chi phí chính xác sẽ được kỹ thuật viên báo chi tiết theo dòng xe trước khi tiến hành.
          </p>
        </div>

        <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse">
              <thead>
                <tr class="bg-brand-navy text-white text-xs sm:text-sm">
                  <th class="py-3 px-3 sm:px-5 font-bold">Hạng mục dịch vụ</th>
                  <th class="py-3 px-3 sm:px-5 font-bold">Chi tiết công việc chính</th>
                  <th class="py-3 px-3 sm:px-5 font-bold text-right whitespace-nowrap">Chi phí tham khảo</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-200 text-xs sm:text-sm">
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-5 font-bold text-brand-navy">Bảo dưỡng cấp 5.000km</td>
                  <td class="py-3 px-3 sm:px-5 text-slate-600">Thay nhớt máy, vệ sinh lọc gió, kiểm tra gầm, lốp và nước làm mát</td>
                  <td class="py-3 px-3 sm:px-5 text-right font-bold text-brand-red whitespace-nowrap">750.000đ – 1.250.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-5 font-bold text-brand-navy">Bảo dưỡng cấp 10.000km – 20.000km</td>
                  <td class="py-3 px-3 sm:px-5 text-slate-600">Thay nhớt, lọc nhớt, lọc gió, bảo dưỡng phanh 4 bánh, đảo lốp</td>
                  <td class="py-3 px-3 sm:px-5 text-right font-bold text-brand-red whitespace-nowrap">1.450.000đ – 2.200.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-5 font-bold text-brand-navy">Bảo dưỡng lớn cấp 40.000km</td>
                  <td class="py-3 px-3 sm:px-5 text-slate-600">Thay toàn bộ dầu nhớt, lọc xăng, bugi, dầu phanh, dầu hộp số, kiểm tra toàn diện</td>
                  <td class="py-3 px-3 sm:px-5 text-right font-bold text-brand-red whitespace-nowrap">Từ 2.800.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-5 font-bold text-brand-navy">Sửa chữa Động cơ – Hộp số</td>
                  <td class="py-3 px-3 sm:px-5 text-slate-600">Xử lý chảy nhớt, máy yếu, hao xăng, đại tu máy &amp; hộp số tự động/số sàn</td>
                  <td class="py-3 px-3 sm:px-5 text-right font-bold text-brand-red whitespace-nowrap">Kiểm tra &amp; báo giá</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-5 font-bold text-brand-navy">Hệ thống Gầm – Lái – Phanh</td>
                  <td class="py-3 px-3 sm:px-5 text-slate-600">Cân chỉnh thước lái, thay phuộc giảm xóc, thay rô-tuyn, bảo dưỡng phanh</td>
                  <td class="py-3 px-3 sm:px-5 text-right font-bold text-brand-red whitespace-nowrap">Từ 350.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-5 font-bold text-brand-navy">Điện – Điện lạnh ô tô</td>
                  <td class="py-3 px-3 sm:px-5 text-slate-600">Bơm gas điều hòa, vệ sinh dàn lạnh, đọc lỗi ECU, sửa máy phát/đề</td>
                  <td class="py-3 px-3 sm:px-5 text-right font-bold text-brand-red whitespace-nowrap">Từ 450.000đ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-3 sm:px-5 font-bold text-brand-navy">Cứu hộ ô tô 24/7 Đà Nẵng</td>
                  <td class="py-3 px-3 sm:px-5 text-slate-600">Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố về xưởng</td>
                  <td class="py-3 px-3 sm:px-5 text-right font-bold text-brand-red whitespace-nowrap">Từ 250.000đ</td>
                </tr>
              </tbody>
            </table>
          </div>
          <div class="p-4 bg-slate-50 border-t border-slate-200 flex flex-col sm:flex-row items-center justify-between gap-3">
            <p class="text-xs text-slate-600 text-center sm:text-left">
              Miễn phí kiểm tra đọc lỗi bằng máy chẩn đoán chuyên dụng khi mang xe trực tiếp đến Garage Quý.
            </p>
            <a href="#bao-gia-form" class="px-5 py-2 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-xs sm:text-sm font-bold transition whitespace-nowrap">
              Yêu cầu báo giá chi tiết
            </a>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== SECTION 8: HÌNH ẢNH THỰC TẾ TẠI GARAGE QUÝ (ĐẦY ĐỦ 9 ẢNH GOOGLE DRIVE) ==================== -->
    <section class="w-full bg-white py-10 sm:py-14">
      <div class="flatsome-container">
        <div class="text-center max-w-2xl mx-auto mb-7 sm:mb-10">
          <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy uppercase tracking-tight">
            Hình Ảnh Thực Tế Tại Garage Quý
          </h2>
          <div class="w-16 h-1 bg-brand-red mx-auto mt-2.5 rounded-full"></div>
          <p class="text-xs sm:text-sm text-slate-600 mt-3">
            Không gian xưởng sửa chữa, trang thiết bị và quy trình chăm sóc xe thực tế hàng ngày tại Garage Quý Đà Nẵng.
          </p>
        </div>

        <div class="grid grid-cols-2 sm:grid-cols-3 gap-2.5 sm:gap-4">
          <button type="button" class="gallery-item group rounded-xl overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100 focus:outline-none">
            <img src="https://drive.google.com/thumbnail?id=1jExzF72wBtUtRnMLuPbChR_xIO2amiqy&sz=w900" data-drive-id="1jExzF72wBtUtRnMLuPbChR_xIO2amiqy" alt="Hình ảnh thực tế tại Garage Quý 1" class="drive-img w-full h-full object-cover group-hover:scale-105 transition duration-300" />
          </button>
          <button type="button" class="gallery-item group rounded-xl overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100 focus:outline-none">
            <img src="https://drive.google.com/thumbnail?id=1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu&sz=w900" data-drive-id="1RyKTw2bLOOM1PRi1lpLvlPdfRtk1Jiuu" alt="Hình ảnh thực tế tại Garage Quý 2" class="drive-img w-full h-full object-cover group-hover:scale-105 transition duration-300" />
          </button>
          <button type="button" class="gallery-item group rounded-xl overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100 focus:outline-none">
            <img src="https://drive.google.com/thumbnail?id=19FKSSFk_7mhto7FhTzZSajWCLP2X7oby&sz=w900" data-drive-id="19FKSSFk_7mhto7FhTzZSajWCLP2X7oby" alt="Hình ảnh thực tế tại Garage Quý 3" class="drive-img w-full h-full object-cover group-hover:scale-105 transition duration-300" />
          </button>
          <button type="button" class="gallery-item group rounded-xl overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100 focus:outline-none">
            <img src="https://drive.google.com/thumbnail?id=1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB&sz=w900" data-drive-id="1SjGfDH-v0IXOcqtUZmiOgF1A3neJyzUB" alt="Hình ảnh thực tế tại Garage Quý 4" class="drive-img w-full h-full object-cover group-hover:scale-105 transition duration-300" />
          </button>
          <button type="button" class="gallery-item group rounded-xl overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100 focus:outline-none">
            <img src="https://drive.google.com/thumbnail?id=1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r&sz=w900" data-drive-id="1twsG_D9GTBmM1x14Wq3N2vERXXd2hX8r" alt="Hình ảnh thực tế tại Garage Quý 5" class="drive-img w-full h-full object-cover group-hover:scale-105 transition duration-300" />
          </button>
          <button type="button" class="gallery-item group rounded-xl overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100 focus:outline-none">
            <img src="https://drive.google.com/thumbnail?id=1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY&sz=w900" data-drive-id="1q8-x6lw-IF9oE4uXyyU8g-vIwEXFjcmY" alt="Hình ảnh thực tế tại Garage Quý 6" class="drive-img w-full h-full object-cover group-hover:scale-105 transition duration-300" />
          </button>
          <button type="button" class="gallery-item group rounded-xl overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100 focus:outline-none">
            <img src="https://drive.google.com/thumbnail?id=1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr&sz=w900" data-drive-id="1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr" alt="Hình ảnh thực tế tại Garage Quý 7" class="drive-img w-full h-full object-cover group-hover:scale-105 transition duration-300" />
          </button>
          <button type="button" class="gallery-item group rounded-xl overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100 focus:outline-none">
            <img src="https://drive.google.com/thumbnail?id=1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN&sz=w900" data-drive-id="1ao5xVECmAkAeT1EviHnuARrHJY5Kq3AN" alt="Hình ảnh thực tế tại Garage Quý 8" class="drive-img w-full h-full object-cover group-hover:scale-105 transition duration-300" />
          </button>
          <button type="button" class="gallery-item group rounded-xl overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100 col-span-2 sm:col-span-1 focus:outline-none">
            <img src="https://drive.google.com/thumbnail?id=1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z&sz=w900" data-drive-id="1ExYuc2uQhI-YWtkyaXWa3-fpebEUr42Z" alt="Hình ảnh thực tế tại Garage Quý 9" class="drive-img w-full h-full object-cover group-hover:scale-105 transition duration-300" />
          </button>
        </div>
      </div>
    </section>

    <!-- ==================== SECTION 9: DANH MỤC BÀI VIẾT & TIN TỨC TRANG CHỦ (3 ẢNH DRIVE TIN TỨC) ==================== -->
    <section id="tin-tuc" class="w-full bg-slate-50 py-10 sm:py-14 border-y border-slate-200">
      <div class="flatsome-container">
        <div class="text-center max-w-2xl mx-auto mb-5 sm:mb-7">
          <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy uppercase tracking-tight">
            Tin Tức &amp; Cẩm Nang Chăm Sóc Ô Tô
          </h2>
          <div class="w-16 h-1 bg-brand-red mx-auto mt-2.5 rounded-full"></div>
        </div>

        <!-- Danh mục bài viết trang chủ (chữ nhỏ gọn, viết liền không xuống dòng) -->
        <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2 mb-6 sm:mb-8">
          <button type="button" data-news-cat="all" class="news-filter-btn nav-single-line px-3 py-1.5 rounded-lg text-[12px] sm:text-[13px] font-semibold bg-brand-navy text-white transition">
            Tất cả bài viết
          </button>
          <button type="button" data-news-cat="bao-duong" class="news-filter-btn nav-single-line px-3 py-1.5 rounded-lg text-[12px] sm:text-[13px] font-semibold bg-white border border-slate-200 text-brand-navy hover:border-brand-red hover:text-brand-red transition">
            Kinh nghiệm bảo dưỡng
          </button>
          <button type="button" data-news-cat="ky-thuat" class="news-filter-btn nav-single-line px-3 py-1.5 rounded-lg text-[12px] sm:text-[13px] font-semibold bg-white border border-slate-200 text-brand-navy hover:border-brand-red hover:text-brand-red transition">
            Kỹ thuật sửa chữa
          </button>
          <button type="button" data-news-cat="an-toan" class="news-filter-btn nav-single-line px-3 py-1.5 rounded-lg text-[12px] sm:text-[13px] font-semibold bg-white border border-slate-200 text-brand-navy hover:border-brand-red hover:text-brand-red transition">
            An toàn &amp; Cứu hộ
          </button>
        </div>

        <!-- 3 bài viết tiêu biểu với 3 ảnh Drive của người dùng -->
        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 sm:gap-6">

          <article data-news-type="bao-duong" class="news-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
              <img
                src="https://drive.google.com/thumbnail?id=1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1&sz=w900"
                data-drive-id="1Q-SrJKiINXm4dsXyn8XqGn3lCTm2h7O1"
                alt="Các mốc bảo dưỡng định kỳ 5.000km, 10.000km, 40.000km chủ xe cần nhớ"
                class="drive-img w-full h-full object-cover hover:scale-105 transition duration-300"
              />
            </div>
            <div class="p-4 flex-1 flex flex-col">
              <div class="text-[11px] font-semibold text-slate-500 mb-1.5">Kinh nghiệm bảo dưỡng • Garage Quý</div>
              <h3 class="text-sm sm:text-base font-bold text-brand-navy leading-snug">
                Các Mốc Bảo Dưỡng Định Kỳ 5.000km – 10.000km – 40.000km Chủ Xe Cần Nhớ
              </h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mt-2 flex-1">
                Tuân thủ đúng lịch thay nhớt máy, lọc nhớt, lọc gió và kiểm tra tổng thể theo từng cấp km giúp tăng tuổi thọ động cơ và tiết kiệm chi phí sửa chữa lớn.
              </p>
              <button
                type="button"
                data-article="0"
                class="read-article-btn mt-3 self-start text-xs sm:text-sm font-bold text-brand-red hover:underline"
              >
                Đọc chi tiết bài viết &rarr;
              </button>
            </div>
          </article>

          <article data-news-type="ky-thuat" class="news-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
              <img
                src="https://drive.google.com/thumbnail?id=1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1&sz=w900"
                data-drive-id="1tGP-z_UF1Of5n-yrcZ8xQcMy8I0Dcii1"
                alt="Dấu hiệu nhận biết hệ thống gầm, thước lái và phanh ô tô cần kiểm tra"
                class="drive-img w-full h-full object-cover hover:scale-105 transition duration-300"
              />
            </div>
            <div class="p-4 flex-1 flex flex-col">
              <div class="text-[11px] font-semibold text-slate-500 mb-1.5">Kỹ thuật sửa chữa • Garage Quý</div>
              <h3 class="text-sm sm:text-base font-bold text-brand-navy leading-snug">
                5 Dấu Hiệu Hệ Thống Gầm – Lái – Phanh Ô Tô Cần Được Kiểm Tra Ngay
              </h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mt-2 flex-1">
                Khi xe có tiếng kêu lục cục qua gờ giảm tốc, vô lăng rung nhẹ hoặc phanh phát ra tiếng rít, chủ xe nên đưa xe kiểm tra thước lái, phuộc và má phanh sớm.
              </p>
              <button
                type="button"
                data-article="1"
                class="read-article-btn mt-3 self-start text-xs sm:text-sm font-bold text-brand-red hover:underline"
              >
                Đọc chi tiết bài viết &rarr;
              </button>
            </div>
          </article>

          <article data-news-type="an-toan" class="news-card bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm hover:shadow-md transition flex flex-col">
            <div class="aspect-[16/10] w-full overflow-hidden bg-slate-100">
              <img
                src="https://drive.google.com/thumbnail?id=1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI&sz=w900"
                data-drive-id="1xGMnyh1VJU2aUqWkzhdEE8DQ5VtI4weI"
                alt="Cách xử lý khi xe chết máy, hết bình ắc quy hoặc xịt lốp giữa đường"
                class="drive-img w-full h-full object-cover hover:scale-105 transition duration-300"
              />
            </div>
            <div class="p-4 flex-1 flex flex-col">
              <div class="text-[11px] font-semibold text-slate-500 mb-1.5">An toàn &amp; Cứu hộ • Garage Quý</div>
              <h3 class="text-sm sm:text-base font-bold text-brand-navy leading-snug">
                Hướng Dẫn Xử Lý An Toàn Khi Xe Hết Bình Ắc Quy Hoặc Gặp Sự Cố Dọc Đường
              </h3>
              <p class="text-xs sm:text-sm text-slate-600 leading-relaxed mt-2 flex-1">
                Những bước bật đèn cảnh báo, đỗ xe đúng vị trí an toàn và liên hệ cứu hộ ô tô 24/7 kịp thời giúp bảo vệ người lái và phương tiện hiệu quả nhất.
              </p>
              <button
                type="button"
                data-article="2"
                class="read-article-btn mt-3 self-start text-xs sm:text-sm font-bold text-brand-red hover:underline"
              >
                Đọc chi tiết bài viết &rarr;
              </button>
            </div>
          </article>

        </div>
      </div>
    </section>

    <!-- ==================== SECTION 10: FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ ==================== -->
    <section id="bao-gia-form" class="w-full bg-brand-navy py-10 sm:py-14 text-white">
      <div class="flatsome-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 lg:gap-10 items-center">
          <div class="lg:col-span-5">
            <p class="text-xs font-bold uppercase tracking-wider text-red-400 mb-1.5">Đặt lịch hẹn &amp; Tư vấn miễn phí</p>
            <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold leading-tight">
              Gửi Yêu Cầu Kiểm Tra &amp; Nhận Báo Giá Nhanh
            </h2>
            <p class="text-xs sm:text-sm text-slate-300 leading-relaxed mt-3">
              Để lại thông tin dòng xe và hạng mục cần bảo dưỡng hoặc sửa chữa, cố vấn kỹ thuật của <strong>Garage Quý Đà Nẵng</strong> sẽ liên hệ tư vấn và gửi báo giá minh bạch trong vòng 15 phút.
            </p>
            <div class="mt-5 space-y-2.5 text-xs sm:text-sm text-slate-200">
              <div class="flex items-center gap-2.5">
                <span class="w-2 h-2 rounded-full bg-brand-red shrink-0"></span>
                <span>Kiểm tra tổng quát &amp; đọc lỗi ECU hoàn toàn miễn phí</span>
              </div>
              <div class="flex items-center gap-2.5">
                <span class="w-2 h-2 rounded-full bg-brand-red shrink-0"></span>
                <span>Ưu tiên tiếp nhận xe ngay, không cần chờ đợi lâu</span>
              </div>
              <div class="flex items-center gap-2.5">
                <span class="w-2 h-2 rounded-full bg-brand-red shrink-0"></span>
                <span>Hỗ trợ cứu hộ kích bình, thay lốp, cẩu kéo 24/7 tại Đà Nẵng</span>
              </div>
            </div>
          </div>

          <div class="lg:col-span-7">
            <form id="quoteRequestForm" class="bg-white text-brand-navy rounded-xl p-5 sm:p-7 shadow-xl">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-3.5">
                <div>
                  <label for="customerName" class="block text-xs font-bold text-slate-700 mb-1">Họ và tên *</label>
                  <input id="customerName" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-red" />
                </div>
                <div>
                  <label for="customerPhone" class="block text-xs font-bold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                  <input id="customerPhone" type="tel" required placeholder="VD: 0905 xxx xxx" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-red" />
                </div>
                <div>
                  <label for="carModel" class="block text-xs font-bold text-slate-700 mb-1">Dòng xe / Đời xe</label>
                  <input id="carModel" type="text" placeholder="VD: Toyota Vios, Mazda 3, Ford Ranger..." class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-red" />
                </div>
                <div>
                  <label for="serviceSelect" class="block text-xs font-bold text-slate-700 mb-1">Dịch vụ cần báo giá *</label>
                  <select id="serviceSelect" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand-red">
                    <option value="Bảo dưỡng định kỳ">Bảo dưỡng định kỳ</option>
                    <option value="Sửa chữa Động cơ – Hộp số">Sửa chữa Động cơ – Hộp số</option>
                    <option value="Sửa chữa Hệ thống Gầm – Lái – Phanh">Sửa chữa Hệ thống Gầm – Lái – Phanh</option>
                    <option value="Điện – Điện lạnh ô tô">Điện – Điện lạnh ô tô</option>
                    <option value="Cứu hộ ô tô 24/7">Cứu hộ ô tô 24/7</option>
                  </select>
                </div>
              </div>
              <div class="mt-3.5">
                <label for="customerNote" class="block text-xs font-bold text-slate-700 mb-1">Tình trạng xe / Ghi chú thêm</label>
                <textarea id="customerNote" rows="3" placeholder="Mô tả tình trạng xe hoặc thời gian dự kiến mang xe tới gara..." class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand-red"></textarea>
              </div>
              <div class="mt-4 flex flex-col sm:flex-row sm:items-center justify-between gap-3">
                <button type="submit" class="w-full sm:w-auto px-6 py-3 rounded-lg bg-brand-red hover:bg-brand-redDark text-white text-sm font-bold transition">
                  Gửi Yêu Cầu &amp; Nhận Báo Giá
                </button>
                <span class="text-[11px] text-slate-500 text-center sm:text-right">
                  Thông tin của bạn được bảo mật tuyệt đối.
                </span>
              </div>

              <!-- Thông báo gửi form thành công (không dùng alert) -->
              <div id="quoteSuccessMsg" class="hidden mt-4 p-3.5 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs sm:text-sm font-medium"></div>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== SECTION 11: LIÊN HỆ, BẢN ĐỒ GOOGLE MAP & FANPAGE NGOÀI TRANG CHỦ ==================== -->
    <section id="lien-he" class="w-full bg-white py-10 sm:py-14">
      <div class="flatsome-container">
        <div class="text-center max-w-2xl mx-auto mb-7 sm:mb-10">
          <h2 class="text-xl sm:text-2xl lg:text-3xl font-extrabold text-brand-navy uppercase tracking-tight">
            Bản Đồ Đường Đi &amp; Kết Nối Fanpage Garage Quý
          </h2>
          <div class="w-16 h-1 bg-brand-red mx-auto mt-2.5 rounded-full"></div>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-5 sm:gap-6 items-stretch">

          <!-- Cột 1: Bản đồ Google Map ngoài trang chủ (7 cột trên PC) -->
          <div class="lg:col-span-7 bg-slate-50 rounded-xl border border-slate-200 overflow-hidden flex flex-col">
            <div class="p-3.5 sm:p-4 bg-white border-b border-slate-200 flex items-center justify-between gap-2">
              <div>
                <h3 class="text-sm sm:text-base font-bold text-brand-navy">Vị Trí Garage Quý Tại Đà Nẵng</h3>
                <p class="text-xs text-slate-600 mt-0.5">Địa chỉ: Thành phố Đà Nẵng • Mở cửa: 07:30 – 17:30 (Cứu hộ 24/7)</p>
              </div>
              <a
                href="https://maps.google.com/?q=Da+Nang+Vietnam"
                target="_blank"
                rel="noopener noreferrer"
                class="nav-single-line px-3 py-1.5 rounded-lg bg-brand-red text-white text-xs font-semibold hover:bg-brand-redDark transition"
              >
                Chỉ đường
              </a>
            </div>
            <div class="w-full flex-1 min-h-[280px] sm:min-h-[340px]">
              <iframe
                title="Bản đồ Google Map Garage Quý Đà Nẵng"
                src="https://maps.google.com/maps?q=%C4%90%C3%A0%20N%E1%BA%B5ng,%20Vi%E1%BB%87t%20Nam&t=&z=13&ie=UTF8&iwloc=&output=embed"
                class="w-full h-full min-h-[280px] sm:min-h-[340px] border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>

          <!-- Cột 2: Khung Fanpage Facebook ngoài trang chủ (5 cột trên PC) -->
          <div class="lg:col-span-5 bg-slate-50 rounded-xl border border-slate-200 overflow-hidden flex flex-col">
            <div class="p-3.5 sm:p-4 bg-white border-b border-slate-200 flex items-center justify-between">
              <div class="flex items-center gap-2">
                <svg class="w-5 h-5 text-[#1877F2]" fill="currentColor" viewBox="0 0 24 24">
                  <path d="M24 12.073C24 5.405 18.627 0 12 0S0 5.405 0 12.073C0 18.1 4.388 23.094 10.125 24v-8.437H7.078v-3.49h3.047V9.41c0-3.025 1.792-4.697 4.533-4.697 1.312 0 2.686.236 2.686.236v2.97h-1.514c-1.491 0-1.956.93-1.956 1.886v2.268h3.328l-.532 3.49h-2.796V24C19.612 23.094 24 18.1 24 12.073z" />
                </svg>
                <h3 class="text-sm sm:text-base font-bold text-brand-navy">Fanpage Chính Thức</h3>
              </div>
              <a
                href="https://www.facebook.com/"
                target="_blank"
                rel="noopener noreferrer"
                class="text-xs font-semibold text-[#1877F2] hover:underline"
              >
                Mở Facebook &rarr;
              </a>
            </div>

            <!-- Giao diện Facebook Page Card tích hợp ảnh bìa thực tế của Garage Quý -->
            <div class="p-4 flex-1 flex flex-col justify-between">
              <div class="bg-white rounded-xl border border-slate-200 overflow-hidden shadow-sm">
                <div class="relative h-36 sm:h-40 w-full bg-brand-navy">
                  <img
                    src="https://drive.google.com/thumbnail?id=1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr&sz=w900"
                    data-drive-id="1wp3WJ9iO4ufpA6A22OrlsJ5NgkX3elAr"
                    alt="Ảnh bìa Fanpage Garage Quý Đà Nẵng"
                    class="drive-img w-full h-full object-cover"
                  />
                  <div class="absolute inset-0 bg-gradient-to-t from-black/75 via-black/25 to-transparent"></div>
                  <div class="absolute bottom-3 left-3 right-3 flex items-center gap-3">
                    <div class="w-12 h-12 rounded-lg bg-brand-navy border-2 border-white flex items-center justify-center shrink-0 shadow">
                      <span class="text-white font-extrabold text-xs leading-none text-center">GQ<br /><span class="text-[8px] text-red-400">AUTO</span></span>
                    </div>
                    <div class="text-white min-w-0">
                      <div class="font-bold text-sm leading-tight">Garage Quý - Sửa Chữa Ô Tô Đà Nẵng</div>
                      <div class="text-[11px] text-slate-200 mt-0.5">5.800+ người theo dõi • Đà Nẵng</div>
                    </div>
                  </div>
                </div>
                <div class="p-3.5">
                  <p class="text-xs text-slate-600 leading-relaxed">
                    Theo dõi Fanpage <strong>Garage Quý</strong> để cập nhật hình ảnh sửa chữa thực tế hàng ngày, ưu đãi bảo dưỡng định kỳ và mẹo chăm sóc xe hữu ích.
                  </p>
                  <div class="grid grid-cols-2 gap-2 mt-3.5">
                    <a
                      href="https://www.facebook.com/"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="py-2 px-3 rounded-lg bg-[#1877F2] hover:bg-[#1465CC] text-white text-xs font-bold text-center transition"
                    >
                      Thích Trang
                    </a>
                    <a
                      href="https://m.me/"
                      target="_blank"
                      rel="noopener noreferrer"
                      class="py-2 px-3 rounded-lg bg-slate-100 hover:bg-slate-200 text-brand-navy text-xs font-bold text-center transition"
                    >
                      Nhắn Tin Tư Vấn
                    </a>
                  </div>
                </div>
              </div>

              <!-- Thông tin liên hệ nhanh bổ sung -->
              <div class="mt-4 bg-white rounded-xl border border-slate-200 p-3.5 space-y-1.5 text-xs text-slate-700">
                <div><strong>Website:</strong> garagequy.com</div>
                <div><strong>Địa chỉ:</strong> TP. Đà Nẵng</div>
                <div><strong>Hotline / Zalo 24/7:</strong> <a href="tel:0905000000" class="text-brand-red font-bold hover:underline">0905.000.000</a></div>
              </div>
            </div>
          </div>

        </div>
      </div>
    </section>

  </main>

  <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
  <footer class="w-full bg-brand-navy text-slate-300 pt-10 pb-20 lg:pb-8 border-t-4 border-brand-red">
    <div class="flatsome-container">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-7 pb-8 border-b border-slate-700/70">

        <!-- Cột 1: Thông tin thương hiệu -->
        <div>
          <div class="flex items-center gap-2 mb-3">
            <svg class="h-8 w-8 shrink-0" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
              <rect x="4" y="4" width="56" height="56" rx="12" fill="#1E2D47" />
              <path d="M32 11C20.4 11 11 20.4 11 32C11 43.6 20.4 53 32 53C38.5 53 44.3 50.1 48.2 45.4L43.2 41.2C40.5 44.5 36.5 46.6 32 46.6C23.9 46.6 17.4 40.1 17.4 32C17.4 23.9 23.9 17.4 32 17.4C37.9 17.4 43 20.9 45.3 26H52.1C49.5 17.3 41.5 11 32 11Z" fill="#C4161C" />
              <path d="M21 33.5C23.5 29.2 28.5 27.5 34.5 27.5C38.8 27.5 42.3 29.1 44.8 31.8H21V33.5Z" fill="#FFFFFF" />
              <path d="M35 35.5L47.5 48L43.5 52L31 39.5L35 35.5Z" fill="#FFFFFF" />
            </svg>
            <div>
              <div class="text-base font-extrabold text-white leading-none">GARAGE <span class="text-brand-red">QUÝ</span></div>
              <div class="text-[10px] text-slate-400 uppercase mt-0.5">garagequy.com</div>
            </div>
          </div>
          <p class="text-xs leading-relaxed text-slate-300">
            Trung tâm sửa chữa, bảo dưỡng định kỳ, điện lạnh và cứu hộ ô tô 24/7 chuyên nghiệp tại Đà Nẵng. Cam kết minh bạch giá, phụ tùng chuẩn và bảo hành tận tâm.
          </p>
        </div>

        <!-- Cột 2: Dịch vụ chính -->
        <div>
          <h4 class="text-sm font-bold text-white uppercase mb-3">Dịch Vụ Sửa Chữa</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#dv-bao-duong" class="hover:text-white transition">Bảo dưỡng định kỳ (5.000km – 40.000km)</a></li>
            <li><a href="#dv-dong-co" class="hover:text-white transition">Sửa chữa Động cơ – Hộp số</a></li>
            <li><a href="#dv-gam-lai-phanh" class="hover:text-white transition">Sửa chữa Hệ thống Gầm – Lái – Phanh</a></li>
            <li><a href="#dv-dien-lanh" class="hover:text-white transition">Điện – Điện lạnh ô tô</a></li>
            <li><a href="#dv-cuu-ho" class="hover:text-white transition">Cứu hộ ô tô 24/7 Đà Nẵng</a></li>
          </ul>
        </div>

        <!-- Cột 3: Danh mục nhanh -->
        <div>
          <h4 class="text-sm font-bold text-white uppercase mb-3">Danh Mục Trang Web</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#trang-chu" class="hover:text-white transition">Trang chủ</a></li>
            <li><a href="#gioi-thieu" class="hover:text-white transition">Giới thiệu</a></li>
            <li><a href="#bang-gia" class="hover:text-white transition">Bảng giá dịch vụ</a></li>
            <li><a href="#tin-tuc" class="hover:text-white transition">Tin tức &amp; Cẩm nang xe</a></li>
            <li><a href="#lien-he" class="hover:text-white transition">Liên hệ &amp; Bản đồ</a></li>
          </ul>
        </div>

        <!-- Cột 4: Thông tin liên hệ -->
        <div>
          <h4 class="text-sm font-bold text-white uppercase mb-3">Thông Tin Liên Hệ</h4>
          <ul class="space-y-2 text-xs">
            <li><strong>Địa chỉ:</strong> TP. Đà Nẵng</li>
            <li><strong>Website:</strong> https://garagequy.com</li>
            <li><strong>Hotline / Cứu hộ 24/7:</strong> <a href="tel:0905000000" class="text-white font-bold hover:text-red-400">0905.000.000</a></li>
            <li><strong>Giờ làm việc:</strong> 07:30 – 17:30 (Thứ 2 – Chủ nhật)</li>
          </ul>
        </div>

      </div>
      <div class="pt-5 text-center text-xs text-slate-400">
        &copy; 2026 Garage Quý (garagequy.com) • Địa chỉ: Đà Nẵng. Thiết kế tối ưu tương thích Flatsome UX Builder.
      </div>
    </div>
  </footer>

  <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT: ZALO, FACEBOOK, HOTLINE (TƯƠNG THÍCH MÁY TÍNH & ĐIỆN THOẠI) ==================== -->
  <!-- Phiên bản Máy tính & Tablet: Thanh dọc góc dưới phải -->
  <div class="hidden sm:flex fixed right-4 bottom-5 z-50 flex-col items-end gap-2.5">
    <a
      href="https://zalo.me/0905000000"
      target="_blank"
      rel="noopener noreferrer"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white px-3.5 py-2.5 rounded-full shadow-lg transition"
      aria-label="Chat Zalo Garage Quý"
    >
      <span class="w-6 h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[10px] flex items-center justify-center">Zalo</span>
      <span class="text-xs font-bold pr-1">Chat Zalo</span>
    </a>

    <a
      href="https://www.facebook.com/"
      target="_blank"
      rel="noopener noreferrer"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1465CC] text-white px-3.5 py-2.5 rounded-full shadow-lg transition"
      aria-label="Facebook Fanpage Garage Quý"
    >
      <svg class="w-5 h-5" fill="currentColor" viewBox="0 0 24 24">
        <path d="M24 12.073C24 5.405 18.627 0 12 0S0 5.405 0 12.073C0 18.1 4.388 23.094 10.125 24v-8.437H7.078v-3.49h3.047V9.41c0-3.025 1.792-4.697 4.533-4.697 1.312 0 2.686.236 2.686.236v2.97h-1.514c-1.491 0-1.956.93-1.956 1.886v2.268h3.328l-.532 3.49h-2.796V24C19.612 23.094 24 18.1 24 12.073z" />
      </svg>
      <span class="text-xs font-bold pr-1">Facebook</span>
    </a>

    <a
      href="tel:0905000000"
      class="pulse-hotline flex items-center gap-2 bg-brand-red hover:bg-brand-redDark text-white px-4 py-2.5 rounded-full shadow-lg transition"
      aria-label="Gọi Hotline Garage Quý"
    >
      <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
      </svg>
      <span class="text-xs font-extrabold">0905.000.000</span>
    </a>
  </div>

  <!-- Phiên bản Điện thoại: Thanh liên hệ 3 nút nổi bật bám đáy màn hình, cân đối không tràn viền -->
  <div class="sm:hidden fixed bottom-0 left-0 right-0 z-50 bg-white border-t border-slate-200 shadow-[0_-4px_12px_rgba(0,0,0,0.08)] px-2 py-2">
    <div class="grid grid-cols-3 gap-2">
      <a href="https://zalo.me/0905000000" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#0068FF] text-white text-xs font-bold">
        <span class="px-1 py-0.5 rounded bg-white text-[#0068FF] text-[9px] font-extrabold leading-none">Zalo</span>
        <span>Zalo</span>
      </a>
      <a href="https://www.facebook.com/" target="_blank" rel="noopener noreferrer" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-[#1877F2] text-white text-xs font-bold">
        <svg class="w-4 h-4 shrink-0" fill="currentColor" viewBox="0 0 24 24">
          <path d="M24 12.073C24 5.405 18.627 0 12 0S0 5.405 0 12.073C0 18.1 4.388 23.094 10.125 24v-8.437H7.078v-3.49h3.047V9.41c0-3.025 1.792-4.697 4.533-4.697 1.312 0 2.686.236 2.686.236v2.97h-1.514c-1.491 0-1.956.93-1.956 1.886v2.268h3.328l-.532 3.49h-2.796V24C19.612 23.094 24 18.1 24 12.073z" />
        </svg>
        <span>Facebook</span>
      </a>
      <a href="tel:0905000000" class="flex items-center justify-center gap-1.5 py-2.5 rounded-lg bg-brand-red text-white text-xs font-bold">
        <svg class="w-4 h-4 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
        </svg>
        <span>Hotline</span>
      </a>
    </div>
  </div>

  <!-- ==================== MODAL XEM ẢNH PHÓNG TO & ĐỌC BÀI VIẾT ==================== -->
  <div id="contentModal" class="hidden fixed inset-0 z-50 bg-black/75 flex items-center justify-center p-3 sm:p-6">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[88vh] overflow-y-auto shadow-2xl">
      <div class="sticky top-0 bg-white border-b border-slate-200 px-4 py-3 flex items-center justify-between gap-3">
        <h3 id="modalTitle" class="text-sm sm:text-base font-bold text-brand-navy"></h3>
        <button id="closeModalBtn" type="button" class="px-2.5 py-1 rounded-lg bg-slate-100 hover:bg-brand-red hover:text-white text-xs font-bold transition">
          Đóng
        </button>
      </div>
      <div id="modalBody" class="p-4 sm:p-5 text-xs sm:text-sm text-slate-700 leading-relaxed"></div>
    </div>
  </div>

  <!-- ==================== JAVASCRIPT XỬ LÝ TƯƠNG TÁC, BANNER TỰ TRƯỢT & FALLBACK ẢNH GOOGLE DRIVE ==================== -->
  <script>
    (function () {
      'use strict';

      /* 1. Xử lý Fallback ảnh Google Drive để luôn hiển thị mượt mà */
      const driveImages = document.querySelectorAll('img.drive-img');
      driveImages.forEach(function (img) {
        img.addEventListener('error', function () {
          const step = Number(img.dataset.fallbackStep || '0');
          const id = img.dataset.driveId;
          if (step === 0 && id) {
            img.dataset.fallbackStep = '1';
            img.src = 'https://lh3.googleusercontent.com/d/' + id + '=w1200';
          } else if (step === 1) {
            img.dataset.fallbackStep = '2';
            const label = encodeURIComponent(img.alt || 'Garage Quy Da Nang');
            img.src = 'https://placehold.co/800x600/141E30/FFFFFF?text=' + label;
          }
        });
      });

      /* 2. Menu di động */
      const mobileMenuBtn = document.getElementById('mobileMenuBtn');
      const mobileMenuPanel = document.getElementById('mobileMenuPanel');
      const mobileServiceToggle = document.getElementById('mobileServiceToggle');
      const mobileServiceSub = document.getElementById('mobileServiceSub');
      const mobileServiceArrow = document.getElementById('mobileServiceArrow');

      if (mobileMenuBtn && mobileMenuPanel) {
        mobileMenuBtn.addEventListener('click', function () {
          mobileMenuPanel.classList.toggle('hidden');
        });
      }

      if (mobileServiceToggle && mobileServiceSub) {
        mobileServiceToggle.addEventListener('click', function () {
          mobileServiceSub.classList.toggle('hidden');
          if (mobileServiceArrow) {
            mobileServiceArrow.classList.toggle('rotate-180');
          }
        });
      }

      document.querySelectorAll('.mobile-nav-link').forEach(function (link) {
        link.addEventListener('click', function () {
          if (mobileMenuPanel) mobileMenuPanel.classList.add('hidden');
        });
      });

      /* 3. Slider 2 Banner tự trượt chuyên nghiệp (hỗ trợ nút bấm, chấm chỉ báo và vuốt cảm ứng) */
      const bannerTrack = document.getElementById('bannerTrack');
      const heroBanner = document.getElementById('heroBanner');
      const prevSlideBtn = document.getElementById('prevSlideBtn');
      const nextSlideBtn = document.getElementById('nextSlideBtn');
      const bannerDots = document.querySelectorAll('.banner-dot');
      let currentSlide = 0;
      const totalSlides = 2;
      let autoSlideTimer = null;

      function updateBanner(index) {
        currentSlide = (index + totalSlides) % totalSlides;
        if (bannerTrack) {
          bannerTrack.style.transform = 'translateX(-' + (currentSlide * 100) + '%)';
        }
        bannerDots.forEach(function (dot, i) {
          if (i === currentSlide) {
            dot.classList.remove('w-2.5', 'bg-slate-300');
            dot.classList.add('w-7', 'bg-brand-red');
          } else {
            dot.classList.remove('w-7', 'bg-brand-red');
            dot.classList.add('w-2.5', 'bg-slate-300');
          }
        });
      }

      function startAutoSlide() {
        stopAutoSlide();
        autoSlideTimer = setInterval(function () {
          updateBanner(currentSlide + 1);
        }, 5000);
      }

      function stopAutoSlide() {
        if (autoSlideTimer) {
          clearInterval(autoSlideTimer);
          autoSlideTimer = null;
        }
      }

      if (prevSlideBtn) {
        prevSlideBtn.addEventListener('click', function () {
          updateBanner(currentSlide - 1);
          startAutoSlide();
        });
      }

      if (nextSlideBtn) {
        nextSlideBtn.addEventListener('click', function () {
          updateBanner(currentSlide + 1);
          startAutoSlide();
        });
      }

      bannerDots.forEach(function (dot) {
        dot.addEventListener('click', function () {
          updateBanner(Number(dot.dataset.slide || '0'));
          startAutoSlide();
        });
      });

      if (heroBanner) {
        heroBanner.addEventListener('mouseenter', stopAutoSlide);
        heroBanner.addEventListener('mouseleave', startAutoSlide);

        let touchStartX = 0;
        heroBanner.addEventListener('touchstart', function (e) {
          touchStartX = e.changedTouches[0].screenX;
          stopAutoSlide();
        }, { passive: true });

        heroBanner.addEventListener('touchend', function (e) {
          const touchEndX = e.changedTouches[0].screenX;
          const diff = touchStartX - touchEndX;
          if (Math.abs(diff) > 35) {
            updateBanner(diff > 0 ? currentSlide + 1 : currentSlide - 1);
          }
          startAutoSlide();
        }, { passive: true });
      }

      startAutoSlide();

      /* 4. Lọc danh mục dịch vụ ngoài trang chủ */
      const catFilterBtns = document.querySelectorAll('.cat-filter-btn');
      const serviceCards = document.querySelectorAll('.service-card');

      catFilterBtns.forEach(function (btn) {
        btn.addEventListener('click', function () {
          const selected = btn.dataset.cat;
          catFilterBtns.forEach(function (b) {
            b.classList.remove('bg-brand-red', 'text-white');
            b.classList.add('bg-slate-100', 'text-brand-navy');
          });
          btn.classList.remove('bg-slate-100', 'text-brand-navy');
          btn.classList.add('bg-brand-red', 'text-white');

          serviceCards.forEach(function (card) {
            if (selected === 'all' || card.dataset.category === selected) {
              card.classList.remove('hidden');
            } else {
              card.classList.add('hidden');
            }
          });
        });
      });

      /* 5. Lọc danh mục bài viết trang chủ */
      const newsFilterBtns = document.querySelectorAll('.news-filter-btn');
      const newsCards = document.querySelectorAll('.news-card');

      newsFilterBtns.forEach(function (btn) {
        btn.addEventListener('click', function () {
          const cat = btn.dataset.newsCat;
          newsFilterBtns.forEach(function (b) {
            b.classList.remove('bg-brand-navy', 'text-white');
            b.classList.add('bg-white', 'text-brand-navy');
          });
          btn.classList.remove('bg-white', 'text-brand-navy');
          btn.classList.add('bg-brand-navy', 'text-white');

          newsCards.forEach(function (card) {
            if (cat === 'all' || card.dataset.newsType === cat) {
              card.classList.remove('hidden');
            } else {
              card.classList.add('hidden');
            }
          });
        });
      });

      /* 6. Chọn nhanh dịch vụ khi nhấn nút Nhận báo giá */
      const serviceSelect = document.getElementById('serviceSelect');
      document.querySelectorAll('.service-quote-link').forEach(function (link) {
        link.addEventListener('click', function () {
          const svc = link.dataset.selectService;
          if (serviceSelect && svc) {
            serviceSelect.value = svc;
          }
        });
      });

      /* 7. Chức năng tìm kiếm trên thanh Header */
      const searchCatalog = [
        { title: 'Bảo dưỡng định kỳ (5.000km, 10.000km, 40.000km)', desc: 'Thay nhớt, lọc nhớt, lọc gió theo cấp', href: '#dv-bao-duong' },
        { title: 'Sửa chữa Động cơ – Hộp số', desc: 'Đại tu máy, hộp số tự động/số sàn, chảy nhớt, máy yếu, hao xăng', href: '#dv-dong-co' },
        { title: 'Sửa chữa Hệ thống Gầm – Lái – Phanh', desc: 'Cân chỉnh thước lái, thay phuộc giảm xóc, phanh, rô-tuyn', href: '#dv-gam-lai-phanh' },
        { title: 'Điện – Điện lạnh ô tô', desc: 'Điều hòa, bơm gas, vệ sinh dàn lạnh, máy đọc lỗi, máy phát', href: '#dv-dien-lanh' },
        { title: 'Cứu hộ ô tô 24/7 Đà Nẵng', desc: 'Kích bình ắc quy, thay lốp dự phòng, cẩu kéo xe gặp sự cố', href: '#dv-cuu-ho' },
        { title: 'Bảng giá dịch vụ Garage Quý', desc: 'Bảng giá bảo dưỡng, sửa chữa và cứu hộ tham khảo', href: '#bang-gia' },
        { title: 'Tin tức & Cẩm nang bảo dưỡng ô tô', desc: 'Bài viết chia sẻ kinh nghiệm chăm sóc và an toàn lái xe', href: '#tin-tuc' }
      ];

      const headerSearchForm = document.getElementById('headerSearchForm');
      const siteSearchInput = document.getElementById('siteSearchInput');
      const searchResultBox = document.getElementById('searchResultBox');
      const searchResultTitle = document.getElementById('searchResultTitle');
      const searchResultList = document.getElementById('searchResultList');
      const closeSearchBtn = document.getElementById('closeSearchBtn');

      if (headerSearchForm) {
        headerSearchForm.addEventListener('submit', function (e) {
          e.preventDefault();
          const keyword = (siteSearchInput.value || '').trim().toLowerCase();
          if (!keyword) {
            searchResultBox.classList.add('hidden');
            return;
          }
          const matches = searchCatalog.filter(function (item) {
            return (item.title + ' ' + item.desc).toLowerCase().includes(keyword);
          });

          searchResultTitle.textContent = matches.length
            ? 'Tìm thấy ' + matches.length + ' kết quả cho "' + siteSearchInput.value.trim() + '":'
            : 'Không tìm thấy kết quả cho "' + siteSearchInput.value.trim() + '". Vui lòng thử từ khóa khác (VD: nhớt, phanh, cứu hộ).';

          searchResultList.innerHTML = matches.map(function (item) {
            return '<a href="' + item.href + '" class="search-hit-link block p-2.5 bg-white rounded-lg border border-slate-200 hover:border-brand-red transition">' +
              '<div class="text-xs font-bold text-brand-navy">' + item.title + '</div>' +
              '<div class="text-[11px] text-slate-500 mt-0.5">' + item.desc + '</div>' +
              '</a>';
          }).join('');

          searchResultBox.classList.remove('hidden');

          document.querySelectorAll('.search-hit-link').forEach(function (el) {
            el.addEventListener('click', function () {
              searchResultBox.classList.add('hidden');
            });
          });
        });
      }

      if (closeSearchBtn) {
        closeSearchBtn.addEventListener('click', function () {
          searchResultBox.classList.add('hidden');
        });
      }

      /* 8. Gửi Form yêu cầu & báo giá (dùng thông báo trực quan trên trang, không dùng alert) */
      const quoteForm = document.getElementById('quoteRequestForm');
      const quoteSuccessMsg = document.getElementById('quoteSuccessMsg');

      if (quoteForm) {
        quoteForm.addEventListener('submit', function (e) {
          e.preventDefault();
          const name = document.getElementById('customerName').value.trim();
          const phone = document.getElementById('customerPhone').value.trim();
          const service = document.getElementById('serviceSelect').value;

          if (!name || !phone) return;

          quoteSuccessMsg.textContent = 'Cảm ơn anh/chị ' + name + '! Garage Quý đã tiếp nhận yêu cầu báo giá dịch vụ "' + service + '" qua số ' + phone + ' và sẽ liên hệ tư vấn trong ít phút.';
          quoteSuccessMsg.classList.remove('hidden');
          quoteForm.reset();
        });
      }

      /* 9. Modal xem ảnh phóng to thực tế & đọc chi tiết bài viết */
      const contentModal = document.getElementById('contentModal');
      const modalTitle = document.getElementById('modalTitle');
      const modalBody = document.getElementById('modalBody');
      const closeModalBtn = document.getElementById('closeModalBtn');

      const articlesData = [
        {
          title: 'Các Mốc Bảo Dưỡng Định Kỳ 5.000km – 10.000km – 40.000km Chủ Xe Cần Nhớ',
          body: '<p class="mb-3">Bảo dưỡng định kỳ đúng mốc là yếu tố quan trọng giúp xe ô tô vận hành êm ái, tiết kiệm nhiên liệu và tránh hư hỏng nặng ngoài ý muốn:</p>' +
            '<ul class="list-disc pl-5 space-y-2 mb-3">' +
            '<li><strong>Mốc 5.000km (Cấp nhỏ):</strong> Thay dầu động cơ, vệ sinh lọc gió động cơ và lọc gió điều hòa, kiểm tra mức nước làm mát, nước rửa kính và áp suất lốp.</li>' +
            '<li><strong>Mốc 10.000km (Cấp trung bình):</strong> Thay nhớt máy, thay lọc nhớt, vệ sinh bảo dưỡng phanh 4 bánh, đảo lốp cân bằng độ mòn.</li>' +
            '<li><strong>Mốc 40.000km (Cấp lớn):</strong> Thay dầu máy, lọc nhớt, lọc gió, lọc xăng, thay dầu hộp số, dầu phanh, nước làm mát, kiểm tra bugi, dây curoa và toàn bộ hệ thống gầm lái.</li>' +
            '</ul><p>Hãy đặt lịch tại <strong>Garage Quý Đà Nẵng</strong> để được kiểm tra 19 hạng mục an toàn miễn phí.</p>'
        },
        {
          title: '5 Dấu Hiệu Hệ Thống Gầm – Lái – Phanh Ô Tô Cần Được Kiểm Tra Ngay',
          body: '<p class="mb-3">Hệ thống gầm, lái và phanh ảnh hưởng trực tiếp đến sự an toàn của mọi chuyến đi. Đừng bỏ qua 5 dấu hiệu sau:</p>' +
            '<ul class="list-disc pl-5 space-y-2 mb-3">' +
            '<li>Xuất hiện tiếng kêu lục cục dưới gầm khi đi qua ổ gà hoặc gờ giảm tốc.</li>' +
            '<li>Vô lăng bị lệch tâm, xe có xu hướng nhao sang một bên khi chạy thẳng.</li>' +
            '<li>Phanh phát ra tiếng rít kim loại hoặc hành trình đạp phanh sâu hơn bình thường.</li>' +
            '<li>Lốp xe mòn không đều ở mép trong hoặc mép ngoài.</li>' +
            '<li>Xe bồng bềnh, giảm xóc chảy dầu hoặc thân xe rung lắc ở tốc độ cao.</li>' +
            '</ul><p>Tại <strong>Garage Quý</strong>, chúng tôi cân chỉnh thước lái, kiểm tra rô-tuyn, phuộc và bảo dưỡng phanh chuẩn kỹ thuật.</p>'
        },
        {
          title: 'Hướng Dẫn Xử Lý An Toàn Khi Xe Hết Bình Ắc Quy Hoặc Gặp Sự Cố Dọc Đường',
          body: '<p class="mb-3">Khi xe bất ngờ không khởi động được, xịt lốp hoặc báo lỗi động cơ trên đường tại Đà Nẵng, chủ xe hãy bình tĩnh thực hiện theo các bước sau:</p>' +
            '<ul class="list-disc pl-5 space-y-2 mb-3">' +
            '<li>Bật ngay đèn cảnh báo nguy hiểm (Hazard) và cố gắng đưa xe sát vào lề đường an toàn.</li>' +
            '<li>Đặt vật cảnh báo cách đuôi xe tối thiểu 20–30m, đặc biệt vào buổi tối hoặc trời mưa.</li>' +
            '<li>Không cố đề máy liên tục nhiều lần nếu nghi ngờ cạn bình ắc quy hoặc ngập nước.</li>' +
            '<li>Liên hệ ngay dịch vụ <strong>Cứu hộ ô tô 24/7 Garage Quý Đà Nẵng</strong> để kỹ thuật viên đến kích bình, thay lốp dự phòng hoặc cẩu kéo xe về xưởng an toàn.</li>' +
            '</ul>'
        }
      ];

      function openModal(title, htmlContent) {
        modalTitle.textContent = title;
        modalBody.innerHTML = htmlContent;
        contentModal.classList.remove('hidden');
      }

      function closeModal() {
        contentModal.classList.add('hidden');
      }

      document.querySelectorAll('.read-article-btn').forEach(function (btn) {
        btn.addEventListener('click', function () {
          const idx = Number(btn.dataset.article || '0');
          const art = articlesData[idx];
          if (art) openModal(art.title, art.body);
        });
      });

      document.querySelectorAll('.gallery-item').forEach(function (btn) {
        btn.addEventListener('click', function () {
          const img = btn.querySelector('img');
          if (img) {
            openModal(img.alt || 'Hình ảnh thực tế Garage Quý', '<img src="' + img.src + '" alt="' + img.alt + '" class="w-full h-auto rounded-lg" />');
          }
        });
      });

      if (closeModalBtn) closeModalBtn.addEventListener('click', closeModal);
      if (contentModal) {
        contentModal.addEventListener('click', function (e) {
          if (e.target === contentModal) closeModal();
        });
      }
    })();
  </script>
</body>
</html>
