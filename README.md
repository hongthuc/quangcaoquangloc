<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />
  <title>Công Ty TNHH Quảng Cáo Quang Lộc - Thiết Kế & Thi Công Bảng Hiệu Đà Nẵng</title>
  <meta name="description" content="Công Ty TNHH Quảng Cáo Quang Lộc (quangcaoquangloc.com) chuyên thiết kế, thi công bảng hiệu chữ nổi Mica, Inox, hộp đèn, LED ma trận, mặt dựng Alu chuyên nghiệp tại 92 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng. Hotline: 0905.643.734." />

  <!-- Open Graph & Thumbnail Chia Sẻ Đường Dẫn (Dùng Logo Trang Web) -->
  <meta property="og:type" content="website" />
  <meta property="og:site_name" content="Công Ty TNHH Quảng Cáo Quang Lộc" />
  <meta property="og:title" content="Công Ty TNHH Quảng Cáo Quang Lộc - quangcaoquangloc.com" />
  <meta property="og:description" content="Chuyên thi công bảng hiệu quảng cáo, chữ nổi Mica, Inox 304, hộp đèn LED, mặt dựng Alu tại Đà Nẵng. Địa chỉ: 92 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng. Hotline: 0905.643.734." />
  <meta property="og:url" content="https://quangcaoquangloc.com/" />
  <meta property="og:image" content="https://lh3.googleusercontent.com/d/1WV6bB1TG7zKwazBbBCVrWWwgQOgw1gZh" />
  <meta property="og:image:secure_url" content="https://lh3.googleusercontent.com/d/1WV6bB1TG7zKwazBbBCVrWWwgQOgw1gZh" />
  <meta property="og:image:alt" content="Logo Công Ty TNHH Quảng Cáo Quang Lộc" />
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content="Công Ty TNHH Quảng Cáo Quang Lộc - Đà Nẵng" />
  <meta name="twitter:description" content="Thiết kế thi công bảng hiệu chữ nổi, hộp đèn, LED, mặt dựng Alu tại Đà Nẵng." />
  <meta name="twitter:image" content="https://lh3.googleusercontent.com/d/1WV6bB1TG7zKwazBbBCVrWWwgQOgw1gZh" />
  <link rel="icon" type="image/png" href="https://lh3.googleusercontent.com/d/1WV6bB1TG7zKwazBbBCVrWWwgQOgw1gZh" />

  <!-- Google Font Inter hỗ trợ đầy đủ tiếng Việt -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              DEFAULT: '#C4161C',
              dark: '#9E1015',
              light: '#FFF1F2',
              gold: '#D99B26',
              goldLight: '#F7C948',
              charcoal: '#1E242B',
            },
          },
        },
      },
    };
  </script>

  <style>
    /* Đảm bảo Box-sizing chuẩn và chống tràn viền tuyệt đối trên mọi màn hình */
    *, *::before, *::after {
      box-sizing: border-box;
    }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      max-width: 100%;
      overflow-x: hidden;
      font-family: 'Inter', sans-serif;
      scroll-behavior: smooth;
      background-color: #ffffff;
      color: #222222;
    }

    /* Chiều ngang giao diện trên máy tính bằng 98% màn hình */
    .ql-container {
      width: 100%;
      padding-left: 12px;
      padding-right: 12px;
      margin-left: auto;
      margin-right: auto;
    }
    @media (min-width: 1024px) {
      .ql-container {
        width: 98%;
        max-width: 98%;
        padding-left: 8px;
        padding-right: 8px;
      }
    }

    /* Tỷ lệ 2 ảnh banner chuẩn kích thước yêu cầu:
       - Điện thoại: 300 x 250 px (tỷ lệ 6/5)
       - Máy tính: 1920 x 1000 px (tỷ lệ 48/25) */
    .banner-ratio {
      position: relative;
      width: 100%;
      aspect-ratio: 300 / 250;
      overflow: hidden;
    }
    @media (min-width: 768px) {
      .banner-ratio {
        aspect-ratio: 1920 / 1000;
      }
    }

    /* Dropdown menu chuẩn Flatsome trên máy tính */
    .nav-dropdown-wrapper:hover .nav-dropdown-menu {
      opacity: 1;
      visibility: visible;
      transform: translateY(0);
    }
    .nav-dropdown-menu {
      opacity: 0;
      visibility: hidden;
      transform: translateY(6px);
      transition: all 0.2s ease;
    }

    /* Hiệu ứng rung nhẹ cho nút Hotline nổi */
    @keyframes pulseRing {
      0% { transform: scale(1); opacity: 0.7; }
      70% { transform: scale(1.38); opacity: 0; }
      100% { transform: scale(1.38); opacity: 0; }
    }
    .hotline-pulse::before {
      content: "";
      position: absolute;
      inset: 0;
      border-radius: 9999px;
      background-color: #C4161C;
      animation: pulseRing 2s cubic-bezier(0.24, 0, 0.38, 1) infinite;
      z-index: -1;
    }

    /* Thanh tiêu đề Section chuẩn Flatsome UX Builder */
    .flatsome-section-title {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: space-between;
      border-bottom: 2px solid #ececec;
      margin-bottom: 1.25rem;
    }
    .flatsome-section-title h2 {
      position: relative;
      padding-bottom: 0.6rem;
      margin-bottom: -2px;
      border-bottom: 2px solid #C4161C;
    }
  </style>
</head>

<body class="bg-white text-slate-800 antialiased">

  <!-- ==================== HEADER (CHUẨN FLATSOME 2 HÀNG) ==================== -->
  <header id="top-header" class="sticky top-0 z-40 w-full bg-white shadow-sm border-b border-slate-200">
    <!-- HÀNG TRÊN: Logo gọn nhỏ + Thanh tìm kiếm + Giỏ hàng (Không để nút Gọi ngay tránh tràn viền) -->
    <div class="ql-container py-2.5">
      <div class="flex items-center justify-between gap-2 sm:gap-4">
        <!-- Nút mở menu trên điện thoại -->
        <button
          id="mobile-menu-open"
          type="button"
          aria-label="Mở danh mục"
          class="lg:hidden inline-flex items-center justify-center p-2.5 rounded-lg text-slate-700 hover:bg-slate-100 focus:outline-none shrink-0"
        >
          <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>

        <!-- Logo chỉnh gọn nhỏ lại + Tên thương hiệu ngắn gọn -->
        <a href="#trang-chu" class="flex items-center gap-2 shrink-0 min-w-0">
          <img
            src="https://lh3.googleusercontent.com/d/1WV6bB1TG7zKwazBbBCVrWWwgQOgw1gZh"
            alt="Logo Công Ty TNHH Quảng Cáo Quang Lộc"
            class="h-9 sm:h-11 w-auto max-w-[115px] sm:max-w-[135px] object-contain rounded"
            onerror="handleImgError(this, '1WV6bB1TG7zKwazBbBCVrWWwgQOgw1gZh', 'QUANG LOC')"
          />
          <div class="hidden sm:flex flex-col leading-tight">
            <span class="text-xs md:text-sm font-extrabold text-brand tracking-tight uppercase">QUẢNG CÁO QUANG LỘC</span>
            <span class="text-[11px] text-slate-500 font-medium">quangcaoquangloc.com</span>
          </div>
        </a>

        <!-- Thanh tìm kiếm (Hiển thị rộng ở giữa trên máy tính & gọn trên điện thoại) -->
        <form id="header-search-form" class="flex-1 max-w-xl mx-1 sm:mx-4">
          <div class="relative flex items-center w-full">
            <input
              id="header-search-input"
              type="text"
              placeholder="Tìm bảng hiệu, chữ nổi, hộp đèn..."
              class="w-full pl-3 sm:pl-4 pr-10 py-2 text-xs sm:text-sm bg-slate-50 border border-slate-300 rounded-full focus:outline-none focus:border-brand focus:bg-white transition"
            />
            <button
              type="submit"
              aria-label="Tìm kiếm"
              class="absolute right-1 top-1/2 -translate-y-1/2 w-8 h-8 flex items-center justify-center rounded-full bg-brand text-white hover:bg-brand-dark transition"
            >
              <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-4.35-4.35m0 0A7.5 7.5 0 1010.5 18a7.5 7.5 0 006.15-3.35z" />
              </svg>
            </button>
          </div>
        </form>

        <!-- Nút Giỏ hàng chuẩn Flatsome -->
        <button
          id="cart-open-btn"
          type="button"
          class="relative inline-flex items-center gap-1.5 px-2.5 sm:px-3.5 py-2 rounded-lg border border-slate-200 hover:border-brand text-slate-700 hover:text-brand transition shrink-0"
        >
          <span class="hidden md:inline text-xs font-semibold uppercase tracking-wide">Giỏ hàng</span>
          <div class="relative">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
            </svg>
            <span
              id="cart-count-badge"
              class="absolute -top-2 -right-2 min-w-[18px] h-[18px] px-1 rounded-full bg-brand text-white text-[10px] font-bold flex items-center justify-center"
            >0</span>
          </div>
        </button>
      </div>
    </div>

    <!-- HÀNG DƯỚI: Thanh danh mục máy tính (Chữ nhỏ gọn, viết liền trên 1 hàng, không xuống dòng tên danh mục) -->
    <nav aria-label="Danh mục chính" class="hidden lg:block w-full bg-brand text-white">
      <div class="ql-container">
        <ul class="flex flex-wrap items-center justify-center gap-x-1 xl:gap-x-3 py-0">
          <li>
            <a href="#trang-chu" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              TRANG CHỦ
            </a>
          </li>
          <li>
            <a href="#gioi-thieu" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              GIỚI THIỆU
            </a>
          </li>

          <!-- Dropdown DỊCH VỤ / LOẠI BẢNG HIỆU -->
          <li class="relative nav-dropdown-wrapper">
            <a href="#dich-vu" class="inline-flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
              <svg class="w-3.5 h-3.5 opacity-90" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <!-- Megamenu phân nhóm rõ ràng -->
            <div class="nav-dropdown-menu absolute left-1/2 -translate-x-1/2 top-full w-[760px] max-w-[92vw] bg-white text-slate-800 shadow-xl rounded-b-xl border border-slate-200 p-5 grid grid-cols-3 gap-5 z-50">
              <div>
                <a href="#cat-chu-noi" class="block text-xs font-bold uppercase text-brand border-b border-slate-200 pb-1.5 mb-2">Bảng hiệu chữ nổi</a>
                <ul class="space-y-1.5 text-xs text-slate-600">
                  <li><a href="#cat-chu-noi" class="hover:text-brand transition block">Chữ nổi Mica (có đèn / không đèn)</a></li>
                  <li><a href="#cat-chu-noi" class="hover:text-brand transition block">Chữ nổi Inox (vàng gương, trắng xước, đồng...)</a></li>
                  <li><a href="#cat-chu-noi" class="hover:text-brand transition block">Chữ nổi Tôn sơn tĩnh điện</a></li>
                  <li><a href="#cat-chu-noi" class="hover:text-brand transition block">Chữ nổi Alu</a></li>
                </ul>

                <a href="#cat-hop-den" class="block text-xs font-bold uppercase text-brand border-b border-slate-200 pb-1.5 mt-4 mb-2">Bảng hiệu hộp đèn</a>
                <ul class="space-y-1.5 text-xs text-slate-600">
                  <li><a href="#cat-hop-den" class="hover:text-brand transition block">Hộp đèn bạt Hiflex / bạt 3M</a></li>
                  <li><a href="#cat-hop-den" class="hover:text-brand transition block">Hộp đèn Mica hút nổi (tròn, vuông, elip)</a></li>
                  <li><a href="#cat-hop-den" class="hover:text-brand transition block">Hộp đèn siêu mỏng (tranh điện)</a></li>
                  <li><a href="#cat-hop-den" class="hover:text-brand transition block">Hộp đèn LED vẫy</a></li>
                </ul>
              </div>

              <div>
                <a href="#cat-den-led" class="block text-xs font-bold uppercase text-brand border-b border-slate-200 pb-1.5 mb-2">Bảng hiệu đèn LED &amp; Điện tử</a>
                <ul class="space-y-1.5 text-xs text-slate-600">
                  <li><a href="#cat-den-led" class="hover:text-brand transition block">Bảng hiệu LED ma trận (chạy chữ)</a></li>
                  <li><a href="#cat-den-led" class="hover:text-brand transition block">Đèn LED Neon Sign (uốn chữ nghệ thuật)</a></li>
                  <li><a href="#cat-den-led" class="hover:text-brand transition block">Màn hình LED quảng cáo</a></li>
                </ul>

                <a href="#cat-mat-dung" class="block text-xs font-bold uppercase text-brand border-b border-slate-200 pb-1.5 mt-4 mb-2">Mặt dựng &amp; Trang trí nội ngoại thất</a>
                <ul class="space-y-1.5 text-xs text-slate-600">
                  <li><a href="#cat-mat-dung" class="hover:text-brand transition block">Ốp mặt dựng Alu (Aluminium)</a></li>
                  <li><a href="#cat-mat-dung" class="hover:text-brand transition block">Vách ngăn CNC / Cắt khắc Laser</a></li>
                  <li><a href="#cat-mat-dung" class="hover:text-brand transition block">Tranh dán tường, decal kính văn phòng</a></li>
                </ul>
              </div>

              <div>
                <a href="#cat-nganh-nghe" class="block text-xs font-bold uppercase text-brand border-b border-slate-200 pb-1.5 mb-2">Dịch vụ theo ngành nghề</a>
                <ul class="space-y-1.5 text-xs text-slate-600">
                  <li><a href="#cat-nganh-nghe" class="hover:text-brand transition block">Bảng hiệu Spa / Thẩm mỹ viện</a></li>
                  <li><a href="#cat-nganh-nghe" class="hover:text-brand transition block">Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng</a></li>
                  <li><a href="#cat-nganh-nghe" class="hover:text-brand transition block">Bảng hiệu Shop thời trang / Showroom</a></li>
                  <li><a href="#cat-nganh-nghe" class="hover:text-brand transition block">Bảng hiệu Công ty / Văn phòng / Nhà xưởng</a></li>
                </ul>
              </div>
            </div>
          </li>

          <!-- Dropdown DỰ ÁN ĐÃ LÀM -->
          <li class="relative nav-dropdown-wrapper">
            <a href="#du-an" class="inline-flex items-center gap-1 px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              <span>DỰ ÁN ĐÃ LÀM</span>
              <svg class="w-3.5 h-3.5 opacity-90" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
              </svg>
            </a>
            <div class="nav-dropdown-menu absolute left-0 top-full w-64 bg-white text-slate-800 shadow-xl rounded-b-xl border border-slate-200 py-2 z-50">
              <a href="#du-an" class="block px-4 py-2 text-xs hover:bg-slate-50 hover:text-brand transition">Bảng hiệu mặt tiền / Mặt dựng Alu</a>
              <a href="#du-an" class="block px-4 py-2 text-xs hover:bg-slate-50 hover:text-brand transition">Hộp đèn / LED vẫy</a>
              <a href="#du-an" class="block px-4 py-2 text-xs hover:bg-slate-50 hover:text-brand transition">Backdrop lễ tân / Văn phòng</a>
              <a href="#du-an" class="block px-4 py-2 text-xs hover:bg-slate-50 hover:text-brand transition">Chữ nổi nghệ thuật / Neon Sign</a>
            </div>
          </li>

          <li>
            <a href="#bang-gia" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              BẢNG GIÁ
            </a>
          </li>
          <li>
            <a href="#tin-tuc" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              TIN TỨC
            </a>
          </li>
          <li>
            <a href="#lien-he" class="block px-2.5 xl:px-3.5 py-2.5 text-[12px] xl:text-[13px] font-semibold uppercase tracking-tight whitespace-nowrap hover:bg-brand-dark transition rounded-sm">
              LIÊN HỆ
            </a>
          </li>
        </ul>
      </div>
    </nav>
  </header>

  <!-- ==================== MOBILE MENU DRAWER ==================== -->
  <div id="mobile-menu-overlay" class="fixed inset-0 bg-black/50 z-50 hidden opacity-0 transition-opacity duration-200"></div>
  <aside
    id="mobile-menu-drawer"
    class="fixed top-0 left-0 h-full w-[82vw] max-w-[320px] bg-white z-50 shadow-2xl transform -translate-x-full transition-transform duration-200 overflow-y-auto flex flex-col"
  >
    <div class="flex items-center justify-between p-4 border-b border-slate-200 bg-brand text-white">
      <div class="flex items-center gap-2">
        <img
          src="https://lh3.googleusercontent.com/d/1WV6bB1TG7zKwazBbBCVrWWwgQOgw1gZh"
          alt="Logo Quang Lộc"
          class="h-8 w-auto bg-white p-0.5 rounded object-contain"
          onerror="handleImgError(this, '1WV6bB1TG7zKwazBbBCVrWWwgQOgw1gZh', 'QL')"
        />
        <span class="text-xs font-bold uppercase tracking-tight">QUẢNG CÁO QUANG LỘC</span>
      </div>
      <button id="mobile-menu-close" type="button" aria-label="Đóng menu" class="p-2 rounded-lg hover:bg-brand-dark">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <nav class="p-3 flex-1 divide-y divide-slate-100 text-sm">
      <a href="#trang-chu" class="mobile-nav-link block py-3 px-2 font-semibold text-slate-800 hover:text-brand">TRANG CHỦ</a>
      <a href="#gioi-thieu" class="mobile-nav-link block py-3 px-2 font-semibold text-slate-800 hover:text-brand">GIỚI THIỆU</a>

      <div class="py-2">
        <button
          type="button"
          class="mobile-acc-btn w-full flex items-center justify-between py-2 px-2 font-semibold text-slate-800 hover:text-brand"
        >
          <span>DỊCH VỤ / LOẠI BẢNG HIỆU</span>
          <svg class="w-4 h-4 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
          </svg>
        </button>
        <div class="mobile-acc-panel hidden pl-3 pr-1 pb-2 space-y-2 text-xs text-slate-600">
          <a href="#cat-chu-noi" class="mobile-nav-link block py-1.5 font-semibold text-brand">• Bảng hiệu chữ nổi</a>
          <a href="#cat-hop-den" class="mobile-nav-link block py-1.5 font-semibold text-brand">• Bảng hiệu hộp đèn</a>
          <a href="#cat-den-led" class="mobile-nav-link block py-1.5 font-semibold text-brand">• Bảng hiệu đèn LED &amp; Điện tử</a>
          <a href="#cat-mat-dung" class="mobile-nav-link block py-1.5 font-semibold text-brand">• Mặt dựng &amp; Trang trí nội ngoại thất</a>
          <a href="#cat-nganh-nghe" class="mobile-nav-link block py-1.5 font-semibold text-brand">• Dịch vụ theo ngành nghề</a>
        </div>
      </div>

      <a href="#du-an" class="mobile-nav-link block py-3 px-2 font-semibold text-slate-800 hover:text-brand">DỰ ÁN ĐÃ LÀM</a>
      <a href="#bang-gia" class="mobile-nav-link block py-3 px-2 font-semibold text-slate-800 hover:text-brand">BẢNG GIÁ</a>
      <a href="#tin-tuc" class="mobile-nav-link block py-3 px-2 font-semibold text-slate-800 hover:text-brand">TIN TỨC</a>
      <a href="#lien-he" class="mobile-nav-link block py-3 px-2 font-semibold text-slate-800 hover:text-brand">LIÊN HỆ</a>
    </nav>

    <div class="p-4 bg-slate-50 border-t border-slate-200 text-xs text-slate-600 space-y-1.5">
      <p class="font-semibold text-slate-800">92 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng</p>
      <p>Hotline: <a href="tel:0905643734" class="font-bold text-brand">0905.643.734</a></p>
      <p>Website: quangcaoquangloc.com</p>
    </div>
  </aside>

  <!-- ==================== MAIN CONTENT ==================== -->
  <main id="trang-chu" class="w-full overflow-x-hidden">

    <!-- ==================== 1. SLIDER 2 BANNER TỰ TRƯỢT 3 GIÂY ==================== -->
    <!-- Kích thước tỷ lệ máy tính: 1920x1000 px | Điện thoại: 300x250 px
         Chữ nổi bật, khoảng cách an toàn cách xa 4 viền banner, không thiếu chữ trên mọi màn hình -->
    <section class="w-full bg-slate-900">
      <div class="ql-container !px-0 lg:!px-0 py-0">
        <div id="hero-slider" class="banner-ratio relative w-full bg-brand-charcoal select-none rounded-none lg:rounded-b-xl">

          <!-- SLIDE 1 -->
          <div class="hero-slide absolute inset-0 w-full h-full transition-opacity duration-700 ease-in-out opacity-100 z-10">
            <!-- Ảnh nền có lớp phủ màu thương hiệu đỏ thẫm - than sang trọng -->
            <img
              src="https://lh3.googleusercontent.com/d/1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN"
              alt="Thi công bảng hiệu chữ nổi và mặt dựng Alu Quang Lộc"
              class="absolute inset-0 w-full h-full object-cover opacity-35"
              onerror="handleImgError(this, '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN', 'QUANG CAO QUANG LOC')"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-[#1a080a]/92 via-[#6e0d12]/80 to-[#1e242b]/85"></div>

            <!-- Khung an toàn (Safe Area) cách xa viền trên/dưới/trái/phải trên cả điện thoại 300x250 và máy tính 1920x1000 -->
            <div class="relative z-10 w-full h-full flex items-center justify-center px-10 py-8 sm:px-16 sm:py-10 md:px-24 md:py-16 lg:px-32 lg:py-20">
              <div class="w-full max-w-5xl grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-8 items-center">
                <div class="md:col-span-8 text-center md:text-left space-y-2 sm:space-y-3 md:space-y-5">
                  <p class="text-[10px] sm:text-xs md:text-sm lg:text-base font-bold uppercase tracking-[0.16em] text-brand-goldLight">
                    CÔNG TY TNHH QUẢNG CÁO QUANG LỘC • ĐÀ NẴNG
                  </p>
                  <h1 class="text-base sm:text-2xl md:text-4xl lg:text-5xl xl:text-6xl font-extrabold text-white leading-tight drop-shadow">
                    THIẾT KẾ &amp; THI CÔNG BẢNG HIỆU CHỮ NỔI CHUYÊN NGHIỆP
                  </h1>
                  <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-slate-100 leading-snug max-w-2xl mx-auto md:mx-0">
                    Chữ nổi Mica, Inox 304 vàng gương, ốp mặt dựng Alu sắc nét — Sản xuất trực tiếp tại xưởng 92 Tôn Đức Thắng, Hòa Khánh.
                  </p>
                  <div class="pt-1 sm:pt-2 flex items-center justify-center md:justify-start gap-2.5 sm:gap-4">
                    <a
                      href="#bao-gia-form"
                      class="inline-block px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand-goldLight hover:bg-brand-gold text-slate-900 font-bold text-[11px] sm:text-xs md:text-sm lg:text-base shadow-lg transition"
                    >
                      NHẬN BÁO GIÁ NGAY
                    </a>
                    <a
                      href="#dich-vu"
                      class="inline-block px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg border border-white/75 text-white hover:bg-white hover:text-brand font-semibold text-[11px] sm:text-xs md:text-sm lg:text-base transition"
                    >
                      XEM DỊCH VỤ
                    </a>
                  </div>
                </div>

                <!-- Ảnh minh họa phụ chỉ hiển thị trên máy tính để cân đối tỷ lệ 1920x1000 -->
                <div class="hidden md:flex md:col-span-4 justify-end">
                  <div class="w-full max-w-[340px] aspect-[4/3] rounded-xl overflow-hidden border-2 border-brand-goldLight/70 shadow-2xl bg-slate-900">
                    <img
                      src="https://lh3.googleusercontent.com/d/1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut"
                      alt="Chữ nổi mica vàng viền inox vàng gương"
                      class="w-full h-full object-cover"
                      onerror="handleImgError(this, '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut', 'CHU NOI MICA')"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- SLIDE 2 -->
          <div class="hero-slide absolute inset-0 w-full h-full transition-opacity duration-700 ease-in-out opacity-0 pointer-events-none z-0">
            <img
              src="https://lh3.googleusercontent.com/d/1USMMiH87hI6eHzomjhOg3mscwjYdpV3t"
              alt="Hộp đèn LED vẫy và Màn hình LED quảng cáo Quang Lộc"
              class="absolute inset-0 w-full h-full object-cover opacity-35"
              onerror="handleImgError(this, '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t', 'LED QUANG CAO')"
            />
            <div class="absolute inset-0 bg-gradient-to-r from-[#121821]/92 via-[#2b1518]/84 to-[#8c1218]/80"></div>

            <!-- Khung an toàn cách xa 4 viền banner -->
            <div class="relative z-10 w-full h-full flex items-center justify-center px-10 py-8 sm:px-16 sm:py-10 md:px-24 md:py-16 lg:px-32 lg:py-20">
              <div class="w-full max-w-5xl grid grid-cols-1 md:grid-cols-12 gap-4 md:gap-8 items-center">
                <div class="md:col-span-8 text-center md:text-left space-y-2 sm:space-y-3 md:space-y-5">
                  <p class="text-[10px] sm:text-xs md:text-sm lg:text-base font-bold uppercase tracking-[0.16em] text-brand-goldLight">
                    GIẢI PHÁP ÁNH SÁNG THƯƠNG HIỆU • QUANGCAOQUANGLOC.COM
                  </p>
                  <h2 class="text-base sm:text-2xl md:text-4xl lg:text-5xl xl:text-6xl font-extrabold text-white leading-tight drop-shadow">
                    HỘP ĐÈN HÚT NỔI, NEON SIGN &amp; MÀN HÌNH LED HIỆN ĐẠI
                  </h2>
                  <p class="text-[11px] sm:text-xs md:text-base lg:text-lg text-slate-100 leading-snug max-w-2xl mx-auto md:mx-0">
                    Nổi bật ngày đêm cho Spa, Quán Cafe, Shop thời trang và Văn phòng — Khảo sát tận nơi miễn phí, bảo hành chu đáo.
                  </p>
                  <div class="pt-1 sm:pt-2 flex items-center justify-center md:justify-start gap-2.5 sm:gap-4">
                    <a
                      href="#du-an"
                      class="inline-block px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-brand hover:bg-brand-dark text-white font-bold text-[11px] sm:text-xs md:text-sm lg:text-base shadow-lg border border-brand-goldLight/60 transition"
                    >
                      XEM DỰ ÁN THỰC TẾ
                    </a>
                    <a
                      href="#bang-gia"
                      class="inline-block px-3.5 py-1.5 sm:px-5 sm:py-2.5 md:px-7 md:py-3 rounded-lg bg-white/15 hover:bg-white hover:text-brand text-white font-semibold text-[11px] sm:text-xs md:text-sm lg:text-base border border-white/60 transition"
                    >
                      BẢNG GIÁ THAM KHẢO
                    </a>
                  </div>
                </div>

                <div class="hidden md:flex md:col-span-4 justify-end">
                  <div class="w-full max-w-[340px] aspect-[4/3] rounded-xl overflow-hidden border-2 border-brand-goldLight/70 shadow-2xl bg-slate-900">
                    <img
                      src="https://lh3.googleusercontent.com/d/1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z"
                      alt="Thi công đèn Neon Sign LED nghệ thuật"
                      class="w-full h-full object-cover"
                      onerror="handleImgError(this, '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z', 'NEON SIGN LED')"
                    />
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Nút chuyển Slide Trái / Phải đặt sát mép ngoài an toàn -->
          <button
            id="slider-prev"
            type="button"
            aria-label="Banner trước"
            class="absolute left-1.5 sm:left-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/40 hover:bg-brand text-white flex items-center justify-center transition"
          >
            <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M15 19l-7-7 7-7" />
            </svg>
          </button>
          <button
            id="slider-next"
            type="button"
            aria-label="Banner sau"
            class="absolute right-1.5 sm:right-4 top-1/2 -translate-y-1/2 z-20 w-7 h-7 sm:w-10 sm:h-10 rounded-full bg-black/40 hover:bg-brand text-white flex items-center justify-center transition"
          >
            <svg class="w-4 h-4 sm:w-5 sm:h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M9 5l7 7-7 7" />
            </svg>
          </button>

          <!-- Chấm tròn chỉ báo Slide ở sát đáy -->
          <div class="absolute bottom-2.5 sm:bottom-4 left-1/2 -translate-x-1/2 z-20 flex items-center gap-2">
            <button type="button" data-slide="0" aria-label="Slide 1" class="slider-dot w-6 h-1.5 sm:w-8 sm:h-2 rounded-full bg-brand-goldLight transition-all"></button>
            <button type="button" data-slide="1" aria-label="Slide 2" class="slider-dot w-2.5 h-1.5 sm:w-3 sm:h-2 rounded-full bg-white/50 hover:bg-white transition-all"></button>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 2. THANH DANH MỤC NHANH TRANG CHỦ (NHỎ GỌN, DỄ DỰNG UX BUILDER) ==================== -->
    <section class="w-full bg-slate-50 border-b border-slate-200 py-3">
      <div class="ql-container">
        <div class="flex flex-wrap items-center justify-center gap-1.5 sm:gap-2">
          <a href="#cat-chu-noi" class="px-2.5 py-1.5 rounded-md bg-white border border-slate-200 hover:border-brand hover:text-brand text-[11px] sm:text-xs font-semibold text-slate-700 whitespace-nowrap transition">Bảng hiệu chữ nổi</a>
          <a href="#cat-hop-den" class="px-2.5 py-1.5 rounded-md bg-white border border-slate-200 hover:border-brand hover:text-brand text-[11px] sm:text-xs font-semibold text-slate-700 whitespace-nowrap transition">Bảng hiệu hộp đèn</a>
          <a href="#cat-den-led" class="px-2.5 py-1.5 rounded-md bg-white border border-slate-200 hover:border-brand hover:text-brand text-[11px] sm:text-xs font-semibold text-slate-700 whitespace-nowrap transition">Đèn LED &amp; Điện tử</a>
          <a href="#cat-mat-dung" class="px-2.5 py-1.5 rounded-md bg-white border border-slate-200 hover:border-brand hover:text-brand text-[11px] sm:text-xs font-semibold text-slate-700 whitespace-nowrap transition">Mặt dựng &amp; Nội ngoại thất</a>
          <a href="#cat-nganh-nghe" class="px-2.5 py-1.5 rounded-md bg-white border border-slate-200 hover:border-brand hover:text-brand text-[11px] sm:text-xs font-semibold text-slate-700 whitespace-nowrap transition">Dịch vụ theo ngành nghề</a>
          <a href="#du-an" class="px-2.5 py-1.5 rounded-md bg-white border border-slate-200 hover:border-brand hover:text-brand text-[11px] sm:text-xs font-semibold text-slate-700 whitespace-nowrap transition">Dự án đã làm</a>
        </div>
      </div>
    </section>

    <!-- ==================== 3. KẾT QUẢ TÌM KIẾM (ẨN MẶC ĐỊNH, HIỆN KHI NGƯỜI DÙNG TÌM KIẾM) ==================== -->
    <section id="search-results-section" class="hidden w-full py-8 bg-brand-light/40 border-b border-brand/20">
      <div class="ql-container">
        <div class="flex items-center justify-between mb-4">
          <h2 id="search-results-title" class="text-sm sm:text-base font-bold text-brand uppercase">Kết quả tìm kiếm</h2>
          <button id="clear-search-btn" type="button" class="text-xs font-semibold text-slate-600 hover:text-brand underline">Xóa bộ lọc</button>
        </div>
        <div id="search-results-grid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- ==================== 4. GIỚI THIỆU NGẮN GỌN (CHUẨN FLATSOME) ==================== -->
    <section id="gioi-thieu" class="w-full py-8 sm:py-10 bg-white">
      <div class="ql-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-center">
          <div class="lg:col-span-7 space-y-3">
            <div class="flatsome-section-title !mb-3">
              <h2 class="text-sm sm:text-base md:text-lg font-bold uppercase text-slate-900 tracking-tight">
                GIỚI THIỆU CÔNG TY TNHH QUẢNG CÁO QUANG LỘC
              </h2>
            </div>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
              <strong>Công Ty TNHH Quảng Cáo Quang Lộc</strong> tọa lạc tại <strong>92 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng</strong> là đơn vị uy tín chuyên tư vấn, thiết kế và thi công trọn gói các hạng mục bảng hiệu quảng cáo, chữ nổi Mica - Inox - Tôn - Alu, hộp đèn hút nổi, đèn LED ma trận, Neon Sign nghệ thuật, ốp mặt dựng Aluminium và trang trí nội ngoại thất cho cửa hàng, doanh nghiệp tại Đà Nẵng và khu vực miền Trung.
            </p>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
              Với xưởng gia công trực tiếp trang bị máy cắt CNC, Laser hiện đại cùng đội ngũ thợ tay nghề cao, Quang Lộc cam kết mang đến sản phẩm bền đẹp, đúng tiến độ và chi phí tối ưu nhất cho khách hàng.
            </p>
            <div class="grid grid-cols-2 sm:grid-cols-4 gap-2.5 pt-2">
              <div class="p-3 rounded-lg bg-slate-50 border border-slate-200 text-center">
                <div class="text-base sm:text-lg font-extrabold text-brand">Xưởng trực tiếp</div>
                <div class="text-[11px] text-slate-500 mt-0.5">Giá gốc không trung gian</div>
              </div>
              <div class="p-3 rounded-lg bg-slate-50 border border-slate-200 text-center">
                <div class="text-base sm:text-lg font-extrabold text-brand">Thiết kế 3D</div>
                <div class="text-[11px] text-slate-500 mt-0.5">Miễn phí phối cảnh mẫu</div>
              </div>
              <div class="p-3 rounded-lg bg-slate-50 border border-slate-200 text-center">
                <div class="text-base sm:text-lg font-extrabold text-brand">Thi công nhanh</div>
                <div class="text-[11px] text-slate-500 mt-0.5">Đúng hẹn khai trương</div>
              </div>
              <div class="p-3 rounded-lg bg-slate-50 border border-slate-200 text-center">
                <div class="text-base sm:text-lg font-extrabold text-brand">Bảo hành dài</div>
                <div class="text-[11px] text-slate-500 mt-0.5">Hỗ trợ bảo trì tận nơi</div>
              </div>
            </div>
          </div>

          <div class="lg:col-span-5">
            <div class="grid grid-cols-2 gap-3">
              <div class="rounded-xl overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100">
                <img
                  src="https://lh3.googleusercontent.com/d/1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc"
                  alt="Công trình mặt dựng Alu Quán sữa chua cô Tây"
                  class="w-full h-full object-cover hover:scale-105 transition duration-500"
                  onerror="handleImgError(this, '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc', 'QUANG LOC')"
                />
              </div>
              <div class="rounded-xl overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100">
                <img
                  src="https://lh3.googleusercontent.com/d/1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6"
                  alt="Backdrop Quầy Lễ Tân Quang Lộc thi công"
                  class="w-full h-full object-cover hover:scale-105 transition duration-500"
                  onerror="handleImgError(this, '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6', 'BACKDROP')"
                />
              </div>
              <div class="col-span-2 rounded-xl overflow-hidden border border-slate-200 aspect-[16/7] bg-slate-100">
                <img
                  src="https://lh3.googleusercontent.com/d/1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy"
                  alt="Gia công chữ nổi inox vàng đồng 304 sắc nét"
                  class="w-full h-full object-cover hover:scale-105 transition duration-500"
                  onerror="handleImgError(this, '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy', 'CHU NOI INOX')"
                />
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 5. DỊCH VỤ / LOẠI BẢNG HIỆU (CHUẨN LƯỚI SẢN PHẨM FLATSOME) ==================== -->
    <!-- Trên điện thoại: chia 2 cột rõ ràng, tên sản phẩm chữ nhỏ chuẩn Flatsome, không tràn hay thiếu chữ,
         % giảm giá nằm góc trái bên trên -->
    <div id="dich-vu" class="w-full bg-[#F7F7F7] py-8 sm:py-10 space-y-10">

      <!-- Nhóm 1: Bảng hiệu chữ nổi -->
      <section id="cat-chu-noi" class="ql-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base font-bold uppercase text-slate-900">BẢNG HIỆU CHỮ NỔI</h2>
          <a href="#bao-gia-form" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap pb-2">Tư vấn báo giá &rarr;</a>
        </div>
        <div id="grid-chu-noi" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- Nhóm 2: Bảng hiệu hộp đèn -->
      <section id="cat-hop-den" class="ql-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base font-bold uppercase text-slate-900">BẢNG HIỆU HỘP ĐÈN</h2>
          <a href="#bao-gia-form" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap pb-2">Tư vấn báo giá &rarr;</a>
        </div>
        <div id="grid-hop-den" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- Nhóm 3: Bảng hiệu đèn LED & Điện tử -->
      <section id="cat-den-led" class="ql-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base font-bold uppercase text-slate-900">BẢNG HIỆU ĐÈN LED &amp; ĐIỆN TỬ</h2>
          <a href="#bao-gia-form" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap pb-2">Tư vấn báo giá &rarr;</a>
        </div>
        <div id="grid-den-led" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- Nhóm 4: Mặt dựng & Trang trí nội ngoại thất -->
      <section id="cat-mat-dung" class="ql-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base font-bold uppercase text-slate-900">MẶT DỰNG &amp; TRANG TRÍ NỘI NGOẠI THẤT</h2>
          <a href="#bao-gia-form" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap pb-2">Tư vấn báo giá &rarr;</a>
        </div>
        <div id="grid-mat-dung" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </section>

      <!-- Nhóm 5: Dịch vụ theo ngành nghề -->
      <section id="cat-nganh-nghe" class="ql-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base font-bold uppercase text-slate-900">DỊCH VỤ THEO NGÀNH NGHỀ</h2>
          <a href="#bao-gia-form" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap pb-2">Tư vấn báo giá &rarr;</a>
        </div>
        <div id="grid-nganh-nghe" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </section>

    </div>

    <!-- ==================== 6. DỰ ÁN ĐÃ LÀM ==================== -->
    <section id="du-an" class="w-full py-10 bg-white">
      <div class="ql-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base font-bold uppercase text-slate-900">DỰ ÁN ĐÃ LÀM</h2>
          <a href="https://www.facebook.com/lebao556144" target="_blank" rel="noopener noreferrer" class="text-xs font-semibold text-brand hover:underline whitespace-nowrap pb-2">Xem thêm trên Fanpage &rarr;</a>
        </div>
        <div id="grid-du-an" class="grid grid-cols-2 sm:grid-cols-2 lg:grid-cols-4 gap-2.5 sm:gap-4"></div>
      </div>
    </section>

    <!-- ==================== 7. BẢNG GIÁ THAM KHẢO ==================== -->
    <section id="bang-gia" class="w-full py-10 bg-[#F7F7F7]">
      <div class="ql-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base font-bold uppercase text-slate-900">BẢNG GIÁ THI CÔNG THAM KHẢO</h2>
          <span class="text-[11px] sm:text-xs text-slate-500 pb-2">Cập nhật tại xưởng Đà Nẵng</span>
        </div>

        <div class="bg-white rounded-xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="overflow-x-auto w-full">
            <table class="w-full text-left border-collapse min-w-[540px]">
              <thead>
                <tr class="bg-brand text-white text-xs sm:text-sm">
                  <th class="py-3 px-4 font-semibold">Hạng mục thi công</th>
                  <th class="py-3 px-4 font-semibold">Quy cách vật tư cơ bản</th>
                  <th class="py-3 px-4 font-semibold text-right">Đơn giá tham khảo</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-200 text-xs sm:text-sm text-slate-700">
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-900">Ốp mặt dựng Alu ngoài trời</td>
                  <td class="py-3 px-4">Khung sắt hộp mạ kẽm, tấm Alu Alcorest / Triều Chen 3mm</td>
                  <td class="py-3 px-4 text-right font-bold text-brand whitespace-nowrap">580.000₫ - 850.000₫ / m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-900">Chữ nổi Mica đèn LED</td>
                  <td class="py-3 px-4">Mica Đài Loan 2-3mm uốn nổi, LED module Hàn Quốc sáng mặt</td>
                  <td class="py-3 px-4 text-right font-bold text-brand whitespace-nowrap">1.450.000₫ - 2.200.000₫ / m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-900">Chữ nổi Inox 304 vàng gương / đồng</td>
                  <td class="py-3 px-4">Inox 304 chống gỉ cắt laser fiber, hắt sáng chân LED</td>
                  <td class="py-3 px-4 text-right font-bold text-brand whitespace-nowrap">2.800.000₫ - 4.200.000₫ / m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-900">Hộp đèn in bạt Hiflex / bạt 3M</td>
                  <td class="py-3 px-4">Khung sắt 25x25, bạt dày xuyên sáng, đèn LED tuýp/thanh</td>
                  <td class="py-3 px-4 text-right font-bold text-brand whitespace-nowrap">480.000₫ - 1.350.000₫ / m²</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-900">Hộp đèn hút nổi Mica 40x60cm</td>
                  <td class="py-3 px-4">Khung nhôm định hình sơn tĩnh điện, in UV 2 mặt, LED siêu sáng</td>
                  <td class="py-3 px-4 text-right font-bold text-brand whitespace-nowrap">1.150.000₫ / bộ</td>
                </tr>
                <tr class="hover:bg-slate-50">
                  <td class="py-3 px-4 font-semibold text-slate-900">Biển LED ma trận / Đèn Neon Sign</td>
                  <td class="py-3 px-4">Module P10 Full Color hoặc dây Silicon Neon Flex 12V tiết kiệm điện</td>
                  <td class="py-3 px-4 text-right font-bold text-brand whitespace-nowrap">1.650.000₫ - 6.500.000₫ / m²</td>
                </tr>
              </tbody>
            </table>
          </div>
          <div class="px-4 py-3 bg-slate-50 border-t border-slate-200 flex flex-col sm:flex-row sm:items-center justify-between gap-2 text-xs text-slate-600">
            <span>* Đơn giá thực tế phụ thuộc vào kích thước, vị trí lắp đặt và bản vẽ chi tiết. Khảo sát &amp; báo giá miễn phí tại Đà Nẵng.</span>
            <a href="#bao-gia-form" class="inline-flex items-center justify-center px-4 py-2 rounded-lg bg-brand text-white font-semibold hover:bg-brand-dark transition shrink-0">Yêu cầu báo giá chi tiết</a>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 8. DANH MỤC CÁC BÀI VIẾT / TIN TỨC TRANG CHỦ ==================== -->
    <section id="tin-tuc" class="w-full py-10 bg-white">
      <div class="ql-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base font-bold uppercase text-slate-900">TIN TỨC &amp; KINH NGHIỆM LÀM BẢNG HIỆU</h2>
          <div id="blog-category-tabs" class="hidden sm:flex items-center gap-1.5 pb-2">
            <button type="button" data-blog-cat="all" class="blog-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-brand text-white">Tất cả</button>
            <button type="button" data-blog-cat="Kinh nghiệm" class="blog-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-slate-100 text-slate-700 hover:text-brand">Kinh nghiệm</button>
            <button type="button" data-blog-cat="Vật liệu" class="blog-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-slate-100 text-slate-700 hover:text-brand">Vật liệu</button>
            <button type="button" data-blog-cat="Xu hướng" class="blog-tab-btn px-2.5 py-1 rounded text-xs font-semibold bg-slate-100 text-slate-700 hover:text-brand">Xu hướng</button>
          </div>
        </div>

        <!-- Danh mục bài viết trên điện thoại -->
        <div class="flex sm:hidden flex-wrap gap-1.5 mb-4">
          <button type="button" data-blog-cat="all" class="blog-tab-btn px-2.5 py-1 rounded text-[11px] font-semibold bg-brand text-white">Tất cả</button>
          <button type="button" data-blog-cat="Kinh nghiệm" class="blog-tab-btn px-2.5 py-1 rounded text-[11px] font-semibold bg-slate-100 text-slate-700">Kinh nghiệm</button>
          <button type="button" data-blog-cat="Vật liệu" class="blog-tab-btn px-2.5 py-1 rounded text-[11px] font-semibold bg-slate-100 text-slate-700">Vật liệu</button>
          <button type="button" data-blog-cat="Xu hướng" class="blog-tab-btn px-2.5 py-1 rounded text-[11px] font-semibold bg-slate-100 text-slate-700">Xu hướng</button>
        </div>

        <div id="grid-tin-tuc" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
      </div>
    </section>

    <!-- ==================== 9. FORM YÊU CẦU & BÁO GIÁ TRANG CHỦ ==================== -->
    <section id="bao-gia-form" class="w-full py-10 bg-slate-50 border-t border-slate-200">
      <div class="ql-container">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
          <!-- Thông tin tư vấn bên trái -->
          <div class="lg:col-span-5 bg-brand text-white rounded-xl p-6 sm:p-8 flex flex-col justify-between shadow-sm">
            <div class="space-y-4">
              <p class="text-xs font-bold uppercase tracking-widest text-brand-goldLight">TƯ VẤN &amp; KHẢO SÁT MIỄN PHÍ</p>
              <h2 class="text-xl sm:text-2xl font-extrabold leading-snug">GỬI YÊU CẦU BÁO GIÁ THI CÔNG BẢNG HIỆU</h2>
              <p class="text-xs sm:text-sm text-white/90 leading-relaxed">
                Để lại thông tin kích thước hoặc loại bảng hiệu bạn cần làm. Kỹ thuật viên của <strong>Công Ty TNHH Quảng Cáo Quang Lộc</strong> sẽ liên hệ tư vấn chất liệu, lên phương án thiết kế và gửi báo giá chi tiết trong vòng 15 phút.
              </p>
              <div class="space-y-2.5 pt-2 text-xs sm:text-sm">
                <div class="flex items-start gap-2.5">
                  <svg class="w-5 h-5 text-brand-goldLight shrink-0 mt-0.5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z" />
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z" />
                  </svg>
                  <span>92 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng</span>
                </div>
                <div class="flex items-center gap-2.5">
                  <svg class="w-5 h-5 text-brand-goldLight shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
                  </svg>
                  <a href="tel:0905643734" class="font-bold text-brand-goldLight hover:underline">Hotline / Zalo: 0905.643.734</a>
                </div>
                <div class="flex items-center gap-2.5">
                  <svg class="w-5 h-5 text-brand-goldLight shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 12a9 9 0 01-9 9m9-9a9 9 0 00-9-9m9 9H3m9 9a9 9 0 01-9-9m9 9c1.657 0 3-4.03 3-9s-1.343-9-3-9m0 18c-1.657 0-3-4.03-3-9s1.343-9 3-9m-9 9a9 9 0 019-9" />
                  </svg>
                  <span>Website: quangcaoquangloc.com</span>
                </div>
              </div>
            </div>

            <div class="mt-6 pt-4 border-t border-white/20 text-xs text-white/80">
              Giờ làm việc: Thứ 2 - Thứ 7 (07:30 - 17:30) • Hỗ trợ tư vấn Zalo 24/7
            </div>
          </div>

          <!-- Form điền yêu cầu bên phải -->
          <div class="lg:col-span-7 bg-white rounded-xl p-6 sm:p-8 border border-slate-200 shadow-sm">
            <form id="quote-form" class="space-y-4">
              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="q-name" class="block text-xs font-semibold text-slate-700 mb-1">Họ và tên *</label>
                  <input id="q-name" type="text" required placeholder="Nhập họ tên của bạn" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand" />
                </div>
                <div>
                  <label for="q-phone" class="block text-xs font-semibold text-slate-700 mb-1">Số điện thoại / Zalo *</label>
                  <input id="q-phone" type="tel" required placeholder="VD: 0905.xxx.xxx" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand" />
                </div>
              </div>

              <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                <div>
                  <label for="q-service" class="block text-xs font-semibold text-slate-700 mb-1">Loại bảng hiệu quan tâm</label>
                  <select id="q-service" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg bg-white focus:outline-none focus:border-brand">
                    <option value="Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)">Bảng hiệu chữ nổi (Mica / Inox / Alu / Tôn)</option>
                    <option value="Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)">Bảng hiệu hộp đèn (Hiflex / Hút nổi / Siêu mỏng / LED vẫy)</option>
                    <option value="Bảng hiệu đèn LED ma trận / Neon Sign / Màn hình LED">Bảng hiệu đèn LED ma trận / Neon Sign / Màn hình LED</option>
                    <option value="Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D">Ốp mặt dựng Alu / Vách ngăn CNC / Tranh 3D</option>
                    <option value="Trọn gói bảng hiệu Spa / Cafe / Shop / Công ty">Trọn gói bảng hiệu Spa / Cafe / Shop / Công ty</option>
                  </select>
                </div>
                <div>
                  <label for="q-size" class="block text-xs font-semibold text-slate-700 mb-1">Kích thước dự kiến (nếu có)</label>
                  <input id="q-size" type="text" placeholder="VD: Ngang 4m x Cao 1.2m" class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand" />
                </div>
              </div>

              <div>
                <label for="q-note" class="block text-xs font-semibold text-slate-700 mb-1">Nội dung yêu cầu chi tiết</label>
                <textarea id="q-note" rows="3" placeholder="Mô tả vị trí lắp đặt, yêu cầu đèn chiếu sáng hoặc tiến độ cần hoàn thiện..." class="w-full px-3.5 py-2.5 text-sm border border-slate-300 rounded-lg focus:outline-none focus:border-brand"></textarea>
              </div>

              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 pt-1">
                <button
                  type="submit"
                  class="px-6 py-3 rounded-lg bg-brand hover:bg-brand-dark text-white text-sm font-bold uppercase tracking-wide shadow transition w-full sm:w-auto"
                >
                  Gửi yêu cầu báo giá
                </button>
                <p class="text-[11px] text-slate-500">Hoặc gọi trực tiếp <a href="tel:0905643734" class="font-bold text-brand">0905.643.734</a> để được hỗ trợ ngay.</p>
              </div>

              <!-- Thông báo gửi form thành công (không dùng alert) -->
              <div id="quote-success-box" class="hidden p-3.5 rounded-lg bg-emerald-50 border border-emerald-200 text-emerald-800 text-xs sm:text-sm font-medium"></div>
            </form>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== 10. GOOGLE MAP & FANPAGE FACEBOOK RA NGOÀI TRANG CHỦ ==================== -->
    <section id="lien-he" class="w-full py-10 bg-white border-t border-slate-200">
      <div class="ql-container">
        <div class="flatsome-section-title">
          <h2 class="text-sm sm:text-base font-bold uppercase text-slate-900">BẢN ĐỒ ĐƯỜNG ĐI &amp; FANPAGE FACEBOOK</h2>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
          <!-- Google Map nhúng trực tiếp trang chủ -->
          <div class="lg:col-span-7 flex flex-col bg-slate-50 rounded-xl border border-slate-200 overflow-hidden shadow-sm">
            <div class="px-4 py-3 bg-white border-b border-slate-200 flex items-center justify-between gap-2">
              <div class="min-w-0">
                <h3 class="text-xs sm:text-sm font-bold text-slate-900 truncate">Bản đồ Công Ty TNHH Quảng Cáo Quang Lộc</h3>
                <p class="text-[11px] sm:text-xs text-slate-500 truncate">92 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng</p>
              </div>
              <a
                href="https://www.google.com/maps/search/?api=1&query=92+Tôn+Đức+Thắng,+Hòa+Khánh,+Đà+Nẵng"
                target="_blank"
                rel="noopener noreferrer"
                class="px-3 py-1.5 rounded-md bg-brand text-white text-[11px] sm:text-xs font-semibold hover:bg-brand-dark transition shrink-0"
              >
                Chỉ đường
              </a>
            </div>
            <div class="w-full h-[300px] sm:h-[360px] bg-slate-200 relative">
              <iframe
                title="Bản đồ Google Map 92 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng"
                src="https://maps.google.com/maps?q=92+T%C3%B4n+%C4%90%E1%BB%A9c+Th%E1%BA%AFng,+H%C3%B2a+Kh%C3%A1nh,+%C4%90%C3%A0+N%E1%BA%B5ng&t=&z=16&ie=UTF8&iwloc=&output=embed"
                class="w-full h-full border-0"
                loading="lazy"
                referrerpolicy="no-referrer-when-downgrade"
              ></iframe>
            </div>
          </div>

          <!-- Fanpage Facebook ra ngoài trang chủ -->
          <div class="lg:col-span-5 flex flex-col bg-slate-50 rounded-xl border border-slate-200 overflow-hidden shadow-sm">
            <div class="px-4 py-3 bg-white border-b border-slate-200 flex items-center justify-between gap-2">
              <div class="flex items-center gap-2 min-w-0">
                <span class="w-6 h-6 rounded-full bg-[#1877F2] text-white flex items-center justify-center shrink-0">
                  <svg class="w-3.5 h-3.5 fill-current" viewBox="0 0 24 24">
                    <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/>
                  </svg>
                </span>
                <div class="min-w-0">
                  <h3 class="text-xs sm:text-sm font-bold text-slate-900 truncate">Fanpage Quảng Cáo Quang Lộc</h3>
                  <p class="text-[11px] text-slate-500 truncate">facebook.com/lebao556144</p>
                </div>
              </div>
              <a
                href="https://www.facebook.com/lebao556144"
                target="_blank"
                rel="noopener noreferrer"
                class="px-3 py-1.5 rounded-md bg-[#1877F2] text-white text-[11px] sm:text-xs font-semibold hover:bg-blue-700 transition shrink-0"
              >
                Theo dõi
              </a>
            </div>

            <!-- Nhúng Facebook Page Plugin + Khối thông tin dự phòng mượt mà -->
            <div class="p-4 flex-1 flex flex-col justify-between gap-4">
              <div class="w-full rounded-lg overflow-hidden bg-white border border-slate-200 flex justify-center">
                <iframe
                  title="Fanpage Công Ty TNHH Quảng Cáo Quang Lộc"
                  src="https://www.facebook.com/plugins/page.php?href=https%3A%2F%2Fwww.facebook.com%2Flebao556144&tabs=timeline&width=500&height=230&small_header=false&adapt_container_width=true&hide_cover=false&show_facepile=true"
                  class="w-full h-[230px] border-0 overflow-hidden"
                  scrolling="no"
                  frameborder="0"
                  allowfullscreen="true"
                  allow="autoplay; clipboard-write; encrypted-media; picture-in-picture; web-share"
                ></iframe>
              </div>

              <!-- Card tóm tắt Fanpage đảm bảo luôn đẹp nếu trình duyệt chặn cookie bên thứ 3 -->
              <div class="bg-white rounded-lg border border-slate-200 p-3.5 flex items-center gap-3">
                <img
                  src="https://lh3.googleusercontent.com/d/1WV6bB1TG7zKwazBbBCVrWWwgQOgw1gZh"
                  alt="Avatar Fanpage Quảng Cáo Quang Lộc"
                  class="w-12 h-12 rounded-lg object-contain border border-slate-200 p-1 shrink-0"
                  onerror="handleImgError(this, '1WV6bB1TG7zKwazBbBCVrWWwgQOgw1gZh', 'QL')"
                />
                <div class="min-w-0 flex-1">
                  <p class="text-xs sm:text-sm font-bold text-slate-900 truncate">Công Ty TNHH Quảng Cáo Quang Lộc</p>
                  <p class="text-[11px] text-slate-500">Cập nhật hình ảnh công trình thực tế mỗi ngày tại Đà Nẵng</p>
                  <a
                    href="https://www.facebook.com/lebao556144"
                    target="_blank"
                    rel="noopener noreferrer"
                    class="inline-block mt-1 text-xs font-semibold text-[#1877F2] hover:underline"
                  >
                    Truy cập Fanpage Facebook &rarr;
                  </a>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ==================== FOOTER CHUẨN FLATSOME ==================== -->
  <footer class="w-full bg-brand-charcoal text-slate-300 border-t-4 border-brand">
    <div class="ql-container py-10">
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-8 text-xs sm:text-sm">
        <!-- Cột 1: Thông tin công ty -->
        <div class="space-y-3">
          <div class="flex items-center gap-2.5">
            <img
              src="https://lh3.googleusercontent.com/d/1WV6bB1TG7zKwazBbBCVrWWwgQOgw1gZh"
              alt="Logo Quảng Cáo Quang Lộc"
              class="h-10 w-auto bg-white p-1 rounded object-contain"
              onerror="handleImgError(this, '1WV6bB1TG7zKwazBbBCVrWWwgQOgw1gZh', 'QUANG LOC')"
            />
            <div>
              <h3 class="text-sm font-bold text-white uppercase">QUẢNG CÁO QUANG LỘC</h3>
              <p class="text-[11px] text-brand-goldLight">quangcaoquangloc.com</p>
            </div>
          </div>
          <p class="text-xs leading-relaxed text-slate-400">
            Công Ty TNHH Quảng Cáo Quang Lộc — Chuyên thiết kế, gia công và lắp đặt bảng hiệu quảng cáo, chữ nổi, hộp đèn LED và mặt dựng Alu trọn gói tại Đà Nẵng.
          </p>
          <ul class="space-y-1.5 text-xs text-slate-300">
            <li><strong class="text-white">Địa chỉ:</strong> 92 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng</li>
            <li><strong class="text-white">Hotline / Zalo:</strong> <a href="tel:0905643734" class="text-brand-goldLight font-semibold hover:underline">0905.643.734</a></li>
            <li><strong class="text-white">Website:</strong> quangcaoquangloc.com</li>
          </ul>
        </div>

        <!-- Cột 2: Dịch vụ bảng hiệu -->
        <div>
          <h4 class="text-xs sm:text-sm font-bold text-white uppercase border-b border-slate-700 pb-2 mb-3">DỊCH VỤ BẢNG HIỆU</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#cat-chu-noi" class="hover:text-brand-goldLight transition">Bảng hiệu chữ nổi Mica, Inox, Tôn, Alu</a></li>
            <li><a href="#cat-hop-den" class="hover:text-brand-goldLight transition">Bảng hiệu hộp đèn Hiflex, Hút nổi, LED vẫy</a></li>
            <li><a href="#cat-den-led" class="hover:text-brand-goldLight transition">Biển LED ma trận, Neon Sign, Màn hình LED</a></li>
            <li><a href="#cat-mat-dung" class="hover:text-brand-goldLight transition">Ốp mặt dựng Alu, Vách CNC, Tranh 3D</a></li>
            <li><a href="#cat-nganh-nghe" class="hover:text-brand-goldLight transition">Bảng hiệu Spa, Cafe, Shop, Công ty</a></li>
          </ul>
        </div>

        <!-- Cột 3: Hỗ trợ khách hàng -->
        <div>
          <h4 class="text-xs sm:text-sm font-bold text-white uppercase border-b border-slate-700 pb-2 mb-3">THÔNG TIN &amp; HỖ TRỢ</h4>
          <ul class="space-y-2 text-xs">
            <li><a href="#gioi-thieu" class="hover:text-brand-goldLight transition">Giới thiệu Công Ty Quang Lộc</a></li>
            <li><a href="#du-an" class="hover:text-brand-goldLight transition">Dự án đã thi công thực tế</a></li>
            <li><a href="#bang-gia" class="hover:text-brand-goldLight transition">Bảng giá thi công tham khảo</a></li>
            <li><a href="#tin-tuc" class="hover:text-brand-goldLight transition">Tin tức &amp; kinh nghiệm làm bảng hiệu</a></li>
            <li><a href="#bao-gia-form" class="hover:text-brand-goldLight transition">Đăng ký khảo sát &amp; báo giá miễn phí</a></li>
          </ul>
        </div>

        <!-- Cột 4: Kết nối nhanh -->
        <div>
          <h4 class="text-xs sm:text-sm font-bold text-white uppercase border-b border-slate-700 pb-2 mb-3">KẾT NỐI VỚI QUANG LỘC</h4>
          <p class="text-xs text-slate-400 mb-3">Liên hệ ngay qua Zalo, Facebook hoặc Hotline để xem mẫu trực tiếp và nhận báo giá tốt nhất.</p>
          <div class="flex flex-wrap gap-2">
            <a href="tel:0905643734" class="px-3 py-2 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs font-semibold transition">Gọi 0905.643.734</a>
            <a href="https://zalo.me/0905643734" target="_blank" rel="noopener noreferrer" class="px-3 py-2 rounded-lg bg-[#0068FF] hover:bg-blue-700 text-white text-xs font-semibold transition">Chat Zalo</a>
            <a href="https://www.facebook.com/lebao556144" target="_blank" rel="noopener noreferrer" class="px-3 py-2 rounded-lg bg-[#1877F2] hover:bg-blue-800 text-white text-xs font-semibold transition">Fanpage</a>
          </div>
        </div>
      </div>
    </div>

    <div class="w-full bg-[#151A1F] py-3.5 border-t border-slate-800">
      <div class="ql-container flex flex-col sm:flex-row items-center justify-between gap-2 text-[11px] sm:text-xs text-slate-400">
        <p>&copy; 2026 Công Ty TNHH Quảng Cáo Quang Lộc — quangcaoquangloc.com. Bảo lưu mọi quyền.</p>
        <p>Địa chỉ: 92 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng</p>
      </div>
    </div>
  </footer>

  <!-- ==================== CÁC NÚT LIÊN HỆ NỔI BẬT (ZALO, FACEBOOK, HOTLINE) ==================== -->
  <!-- Tương thích hoàn hảo trên máy tính và điện thoại, không che nội dung, không tràn viền -->
  <div class="fixed bottom-4 right-3 sm:bottom-6 sm:right-5 z-40 flex flex-col items-end gap-2.5">
    <!-- Nút Zalo -->
    <a
      href="https://zalo.me/0905643734"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Chat Zalo Quang Lộc"
      class="group flex items-center gap-2 bg-[#0068FF] hover:bg-[#0055D4] text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition"
    >
      <span class="hidden sm:inline text-xs font-bold tracking-wide">Chat Zalo</span>
      <span class="w-6 h-6 sm:w-6 sm:h-6 rounded-full bg-white text-[#0068FF] font-extrabold text-[11px] flex items-center justify-center shrink-0">Zalo</span>
    </a>

    <!-- Nút Facebook -->
    <a
      href="https://www.facebook.com/lebao556144"
      target="_blank"
      rel="noopener noreferrer"
      aria-label="Fanpage Facebook Quang Lộc"
      class="group flex items-center gap-2 bg-[#1877F2] hover:bg-[#1464CC] text-white rounded-full p-2.5 sm:px-3.5 sm:py-2.5 shadow-lg transition"
    >
      <span class="hidden sm:inline text-xs font-bold tracking-wide">Facebook</span>
      <svg class="w-6 h-6 fill-current shrink-0" viewBox="0 0 24 24">
        <path d="M22 12c0-5.523-4.477-10-10-10S2 6.477 2 12c0 4.991 3.657 9.128 8.438 9.878v-6.987h-2.54V12h2.54V9.797c0-2.506 1.492-3.89 3.777-3.89 1.094 0 2.238.195 2.238.195v2.46h-1.26c-1.243 0-1.63.771-1.63 1.562V12h2.773l-.443 2.89h-2.33v6.988C18.343 21.128 22 16.991 22 12z"/>
      </svg>
    </a>

    <!-- Nút Hotline nổi bật -->
    <a
      href="tel:0905643734"
      aria-label="Gọi Hotline 0905.643.734"
      class="hotline-pulse relative flex items-center gap-2 bg-brand hover:bg-brand-dark text-white rounded-full p-2.5 sm:px-4 sm:py-2.5 shadow-xl transition"
    >
      <span class="hidden sm:inline text-xs font-extrabold tracking-wide">0905.643.734</span>
      <svg class="w-6 h-6 shrink-0" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z" />
      </svg>
    </a>
  </div>

  <!-- ==================== MODAL XEM NHANH SẢN PHẨM / BÀI VIẾT ==================== -->
  <div id="detail-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-3 sm:p-4 bg-black/60">
    <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto shadow-2xl relative">
      <button
        id="detail-modal-close"
        type="button"
        aria-label="Đóng cửa sổ"
        class="absolute top-3 right-3 z-10 w-8 h-8 rounded-full bg-slate-100 hover:bg-brand hover:text-white flex items-center justify-center transition"
      >
        <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
      <div id="detail-modal-body" class="p-4 sm:p-6"></div>
    </div>
  </div>

  <!-- ==================== GIỎ HÀNG DRAWER (CHUẨN FLATSOME) ==================== -->
  <div id="cart-overlay" class="fixed inset-0 bg-black/50 z-50 hidden opacity-0 transition-opacity duration-200"></div>
  <aside
    id="cart-drawer"
    class="fixed top-0 right-0 h-full w-[88vw] max-w-[360px] bg-white z-50 shadow-2xl transform translate-x-full transition-transform duration-200 flex flex-col"
  >
    <div class="flex items-center justify-between p-4 border-b border-slate-200">
      <h3 class="text-sm font-bold uppercase text-slate-900">Giỏ hàng dự toán</h3>
      <button id="cart-close-btn" type="button" aria-label="Đóng giỏ hàng" class="p-1.5 rounded-lg hover:bg-slate-100">
        <svg class="w-5 h-5 text-slate-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
        </svg>
      </button>
    </div>

    <div id="cart-items-container" class="flex-1 overflow-y-auto p-4 space-y-3"></div>

    <div class="p-4 border-t border-slate-200 bg-slate-50 space-y-3">
      <div class="flex items-center justify-between text-sm">
        <span class="font-semibold text-slate-700">Tạm tính dự toán:</span>
        <span id="cart-total-price" class="font-extrabold text-brand text-base">0₫</span>
      </div>
      <a
        href="#bao-gia-form"
        id="cart-checkout-btn"
        class="block w-full text-center py-2.5 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs sm:text-sm font-bold uppercase transition"
      >
        Gửi danh sách nhận báo giá
      </a>
    </div>
  </aside>

  <!-- ==================== TOAST THÔNG BÁO (THAY THẾ ALERT) ==================== -->
  <div
    id="toast-box"
    class="fixed bottom-4 left-1/2 -translate-x-1/2 z-50 hidden px-4 py-2.5 rounded-lg bg-slate-900 text-white text-xs sm:text-sm font-medium shadow-xl max-w-[90vw] text-center"
  ></div>

  <!-- ==================== JAVASCRIPT LOGIC ==================== -->
  <script>
    /**
     * Hàm xử lý lỗi ảnh Google Drive đa tầng:
     * Bước 1: Dùng link trực tiếp lh3.googleusercontent.com/d/{id}
     * Bước 2 (nếu lỗi): Chuyển sang drive.google.com/thumbnail?id={id}&sz=w1000
     * Bước 3 (nếu vẫn lỗi): Dùng ảnh placeholder rõ chữ
     */
    function handleImgError(imgEl, driveId, labelText) {
      const retryCount = parseInt(imgEl.getAttribute('data-retry') || '0', 10);
      if (retryCount === 0 && driveId) {
        imgEl.setAttribute('data-retry', '1');
        imgEl.src = 'https://drive.google.com/thumbnail?id=' + driveId + '&sz=w1000';
      } else {
        imgEl.onerror = null;
        imgEl.src = 'https://placehold.co/600x450/f8fafc/C4161C?text=' + encodeURIComponent(labelText || 'Quang Loc');
      }
    }

    /**
     * Định dạng tiền VNĐ chuẩn Flatsome
     */
    function formatVND(amount) {
      return Number(amount).toLocaleString('vi-VN') + '₫';
    }

    /**
     * Hiển thị thông báo ngắn Toast (không dùng alert)
     */
    let toastTimer = null;
    function showToast(message) {
      const toast = document.getElementById('toast-box');
      if (!toast) return;
      toast.textContent = message;
      toast.classList.remove('hidden');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('hidden');
      }, 2800);
    }

    // ==================== DỮ LIỆU SẢN PHẨM & DỊCH VỤ (ĐÚNG TÊN & LINK ẢNH GOOGLE DRIVE) ====================
    const PRODUCTS = [
      // 1. Bảng hiệu chữ nổi
      {
        id: 'p1',
        group: 'chu-noi',
        subCategory: 'Chữ nổi Mica (có đèn / không đèn)',
        name: 'Chữ nổi mica vàng, viền inox vàng gương',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        oldPrice: 2200000,
        price: 1850000,
        unit: '/m²',
        desc: 'Mặt chữ mica vàng Đài Loan dày 3mm kết hợp viền inox 304 vàng gương sáng bóng, gắn LED hắt sáng nổi bật cả ban ngày lẫn ban đêm.'
      },
      {
        id: 'p2',
        group: 'chu-noi',
        subCategory: 'Chữ nổi Inox (vàng gương, trắng xước, đồng...)',
        name: 'Chữ nổi inox vàng đồng 304',
        driveId: '1Q6V9g-FSJEQVV14hkUCmHU_WAIRrFzmy',
        oldPrice: 3800000,
        price: 3200000,
        unit: '/m²',
        desc: 'Gia công bằng inox 304 cao cấp chống oxy hóa ngoài trời, cắt laser fiber chính xác, uốn hông sắc nét sang trọng cho công ty, showroom.'
      },
      {
        id: 'p3',
        group: 'chu-noi',
        subCategory: 'Chữ nổi Tôn sơn tĩnh điện',
        name: 'Chữ Tôn Sơn Tĩnh Điện',
        driveId: '1TshEeIrMXrAU_l5PWq8F-oRKmQSUlcOV',
        oldPrice: 1900000,
        price: 1550000,
        unit: '/m²',
        desc: 'Chữ nổi tôn mạ kẽm sơn tĩnh điện độ bền cao, chịu lực gió tốt, phù hợp làm bộ chữ khổ lớn trên mái tòa nhà, nhà xưởng, mặt tiền rộng.'
      },
      {
        id: 'p4',
        group: 'chu-noi',
        subCategory: 'Chữ nổi Alu',
        name: 'Chữ nổi Alu',
        driveId: '11x4Xh18vRUX0F8TfJ6fsrQTIcqeaw48K',
        oldPrice: 1500000,
        price: 1250000,
        unit: '/m²',
        desc: 'Chữ nổi chất liệu Aluminium nhẹ, bền màu, chi phí hợp lý, thích hợp thi công bảng hiệu cửa hàng và bảng chữ nổi ngoài trời.'
      },

      // 2. Bảng hiệu hộp đèn
      {
        id: 'p5',
        group: 'hop-den',
        subCategory: 'Hộp đèn bạt Hiflex / bạt 3M',
        name: 'Hộp đèn in bạt Hiflex',
        driveId: '1ZEvhtp7yak4WrE_QgIMjtqWc6b2pjO0i',
        oldPrice: 750000,
        price: 620000,
        unit: '/m²',
        desc: 'Khung sắt hộp mạ kẽm chắc chắn, in bạt Hiflex hoặc bạt 3M xuyên sáng sắc nét, hệ thống đèn LED chiếu sáng tiết kiệm điện.'
      },
      {
        id: 'p6',
        group: 'hop-den',
        subCategory: 'Hộp đèn Mica hút nổi (tròn, vuông, elip)',
        name: 'Hộp đèn hút nổi mica chữ nhật 40cmx60cm',
        driveId: '1jjVZEZ9Ajv31dksuOGiv7a-4WKYAmNwk',
        oldPrice: 1450000,
        price: 1150000,
        unit: '/bộ',
        desc: 'Hộp đèn mica hút nổi 2 mặt kích thước 40x60cm, khung nhôm định hình bền đẹp, in UV sắc nét kèm tay treo lắp đặt nhanh chóng.'
      },
      {
        id: 'p7',
        group: 'hop-den',
        subCategory: 'Hộp đèn siêu mỏng (tranh điện)',
        name: 'Hộp đèn siêu mỏng',
        driveId: '1yuCXyWds67pZro1BWb9Nutx4vB1TJnV_',
        oldPrice: 1650000,
        price: 1350000,
        unit: '/m²',
        desc: 'Tranh điện hộp đèn siêu mỏng nắp hít/nắp bật dễ thay hình ảnh, ánh sáng đều mịn chuyên dùng cho menu quán ăn, spa, thang máy, showroom.'
      },
      {
        id: 'p8',
        group: 'hop-den',
        subCategory: 'Hộp đèn LED vẫy',
        name: 'Hộp Đèn LED Vẫy',
        driveId: '1ytxsaMb693Imk16HhcQ5TDHgAbn2kpY8',
        oldPrice: 2100000,
        price: 1750000,
        unit: '/bộ',
        desc: 'Biển LED vẫy 2 mặt hiệu ứng nhấp nháy thu hút người đi đường từ xa, bóng LED siêu sáng chống nước tiêu chuẩn ngoài trời.'
      },

      // 3. Bảng hiệu đèn LED & Điện tử
      {
        id: 'p9',
        group: 'den-led',
        subCategory: 'Bảng hiệu LED ma trận (chạy chữ)',
        name: 'Biển LED ma trận',
        driveId: '1-IwyYV303hzGkMaMufQrhDC9A6xWaV0E',
        oldPrice: 7200000,
        price: 6200000,
        unit: '/m²',
        desc: 'Bảng LED ma trận chạy chữ đổi nội dung linh hoạt qua điện thoại/Wifi, hiển thị thông báo khuyến mãi rõ nét cả ban ngày lẫn ban đêm.'
      },
      {
        id: 'p10',
        group: 'den-led',
        subCategory: 'Đèn LED Neon Sign (uốn chữ nghệ thuật)',
        name: 'Thi công đèn Neon Sign LED',
        driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
        oldPrice: 1950000,
        price: 1600000,
        unit: '/bộ',
        desc: 'Uốn chữ nghệ thuật bằng dây LED Neon Silicon 12V an toàn, không tỏa nhiệt, đa dạng màu sắc trang trí quán cafe, tiệm nail, góc check-in.'
      },
      {
        id: 'p11',
        group: 'den-led',
        subCategory: 'Màn hình LED quảng cáo',
        name: 'Màn hình LED quảng cáo',
        driveId: '1USMMiH87hI6eHzomjhOg3mscwjYdpV3t',
        oldPrice: 16500000,
        price: 14500000,
        unit: '/m²',
        desc: 'Thi công màn hình LED quảng cáo trong nhà và ngoài trời độ phân giải cao, trình chiếu video sống động cho hội trường, showroom, mặt tiền.'
      },

      // 4. Mặt dựng & Trang trí nội ngoại thất
      {
        id: 'p12',
        group: 'mat-dung',
        subCategory: 'Ốp mặt dựng Alu (Aluminium)',
        name: 'Thi công tấm ALu',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        oldPrice: 780000,
        price: 650000,
        unit: '/m²',
        desc: 'Ốp mặt dựng Aluminium phẳng mịn, ron đường sắc sảo, cách nhiệt tốt, mang lại diện mạo mặt tiền hiện đại và sang trọng cho công trình.'
      },
      {
        id: 'p13',
        group: 'mat-dung',
        subCategory: 'Vách ngăn CNC / Cắt khắc Laser',
        name: 'Vách ngăn CNC',
        driveId: '1PJ9_XZlkv3TxRKt6_VQ69kOn0x-ayG3u',
        oldPrice: 1350000,
        price: 1100000,
        unit: '/m²',
        desc: 'Cắt khắc vách ngăn CNC hoa văn tinh xảo trên vật liệu gỗ MDF, nhựa PVC, Alu, Formex tạo điểm nhấn ngăn không gian tinh tế.'
      },
      {
        id: 'p14',
        group: 'mat-dung',
        subCategory: 'Tranh dán tường, decal kính văn phòng',
        name: 'Tranh Dán Tường 3D',
        driveId: '1gEF5dyPZVWtx-t0U232AD8dkFRMuYv0Z',
        oldPrice: 320000,
        price: 250000,
        unit: '/m²',
        desc: 'In UV tranh dán tường 3D khổ lớn sắc nét, decal dán kính mờ cắt logo văn phòng thi công sạch đẹp, độ bền màu lâu dài.'
      },

      // 5. Dịch vụ theo ngành nghề
      {
        id: 'p15',
        group: 'nganh-nghe',
        subCategory: 'Bảng hiệu Spa / Thẩm mỹ viện',
        name: 'Bảng Quảng Cáo Spa',
        driveId: '1yrluJrYy9eBha9EyjVqXCHSfitifufGi',
        oldPrice: 12500000,
        price: 10800000,
        unit: '/gói',
        desc: 'Thiết kế và thi công trọn gói bảng hiệu Spa, Thẩm mỹ viện tinh tế, sang trọng với chữ nổi inox vàng gương, đèn hắt sáng ấm áp.'
      },
      {
        id: 'p16',
        group: 'nganh-nghe',
        subCategory: 'Bảng hiệu Quán Cafe / Trà sữa / Nhà hàng',
        name: 'Bảng hiệu Quán Cafe',
        driveId: '1uFmzVZ9x3yK2OGv_9tN_Z2J33XV3Z8eC',
        oldPrice: 9800000,
        price: 8400000,
        unit: '/gói',
        desc: 'Giải pháp bảng hiệu phong cách trẻ trung cho quán Cafe, Trà sữa, Nhà hàng kết hợp hộp đèn hút nổi, chữ nổi LED và đèn trang trí.'
      },
      {
        id: 'p17',
        group: 'nganh-nghe',
        subCategory: 'Bảng hiệu Shop thời trang / Showroom',
        name: 'Bảng hiệu Shop thời trang',
        driveId: '1TCAAv9Svq_kbrKWU32xEGsK7FveSN614',
        oldPrice: 11200000,
        price: 9500000,
        unit: '/gói',
        desc: 'Thi công bảng hiệu Shop thời trang, Showroom hiện đại, làm nổi bật nhận diện thương hiệu và thu hút khách hàng ngay từ cái nhìn đầu tiên.'
      },
      {
        id: 'p18',
        group: 'nganh-nghe',
        subCategory: 'Bảng hiệu Công ty / Văn phòng / Nhà xưởng',
        name: 'Bảng hiệu Công ty',
        driveId: '1C0Z2-gJ7DzmXoYHUz5zqADlBntYW5nOY',
        oldPrice: 8500000,
        price: 7200000,
        unit: '/gói',
        desc: 'Thi công bảng hiệu Công ty, Văn phòng, Nhà xưởng chuẩn nhận diện chuyên nghiệp, kèm bảng tên công ty inox/mica và backdrop lễ tân.'
      }
    ];

    // ==================== DỮ LIỆU DỰ ÁN ĐÃ LÀM ====================
    const PROJECTS = [
      {
        id: 'pr1',
        category: 'Bảng hiệu mặt tiền / Mặt dựng Alu',
        name: 'Quán sữa chua cô Tây',
        driveId: '1lrCUSWJyr4im-4BWgLAL5K9RCJRVKIFc',
        location: 'Đà Nẵng',
        desc: 'Thi công trọn gói mặt dựng Alu kết hợp chữ nổi đèn LED mặt tiền nổi bật, hoàn thiện đúng tiến độ khai trương.'
      },
      {
        id: 'pr2',
        category: 'Hộp đèn / LED vẫy',
        name: 'Văn phòng bảo hiểm nhân thọ Hàn Quốc',
        driveId: '1mR0MMFVFvYr_hPUG0iqEz0XckK0kWJBb',
        location: 'Đà Nẵng',
        desc: 'Gia công và lắp đặt hệ thống hộp đèn quảng cáo, biển vẫy nhận diện thương hiệu chuẩn quy cách sắc nét.'
      },
      {
        id: 'pr3',
        category: 'Backdrop lễ tân / Văn phòng',
        name: 'Backdrop Quầy Lễ Tân',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        location: 'Đà Nẵng',
        desc: 'Thi công vách backdrop quầy lễ tân văn phòng kết hợp logo chữ nổi sang trọng, nâng tầm hình ảnh doanh nghiệp.'
      },
      {
        id: 'pr4',
        category: 'Chữ nổi nghệ thuật / Neon Sign',
        name: 'Chữ nổi nghệ thuật',
        driveId: '1_Ybj3TjwIs4Pt_HQz9I20V0a46Vo7R6e',
        location: 'Đà Nẵng',
        desc: 'Chế tác bộ chữ nổi nghệ thuật và hiệu ứng ánh sáng LED tinh tế, tạo điểm nhấn thẩm mỹ cao cho không gian kinh doanh.'
      }
    ];

    // ==================== DỮ LIỆU BÀI VIẾT / TIN TỨC TRANG CHỦ ====================
    const BLOG_POSTS = [
      {
        id: 'b1',
        category: 'Kinh nghiệm',
        date: '18/12/2026',
        title: 'Kinh nghiệm chọn bảng hiệu chữ nổi Mica hay Inox 304 bền đẹp tại Đà Nẵng',
        driveId: '1eltuZPPzWU59Xlu4KUlzd0CXNowtyyut',
        excerpt: 'So sánh độ bền, thẩm mỹ và chi phí giữa chữ nổi Mica gắn LED và chữ nổi Inox 304 chống ăn mòn vùng biển miền Trung.',
        content: 'Tại khu vực khí hậu nắng gió như Đà Nẵng, việc chọn đúng vật liệu làm bảng hiệu giúp kéo dài tuổi thọ công trình từ 5-10 năm. Chữ nổi Mica có ưu điểm đa dạng màu sắc, xuyên sáng tốt vào ban đêm; trong khi đó chữ nổi Inox 304 vàng gương hoặc trắng xước mang lại vẻ đẳng cấp, không gỉ sét. Kết hợp mặt Mica viền Inox vàng gương là giải pháp được nhiều khách hàng tại Quảng Cáo Quang Lộc ưa chuộng nhất.'
      },
      {
        id: 'b2',
        category: 'Vật liệu',
        date: '12/12/2026',
        title: 'Vì sao mặt dựng Alu luôn là lựa chọn hàng đầu khi cải tạo mặt tiền cửa hàng?',
        driveId: '1fP9zmgUXoK61CXrJ59WUcIhjqfBf77YN',
        excerpt: 'Tấm ốp Aluminium nhẹ, phẳng đẹp, che khuyết điểm tường cũ hiệu quả và dễ kết hợp nhiều loại chữ nổi quảng cáo.',
        content: 'Ốp mặt dựng Alu giúp biến hóa mặt tiền cửa hàng, showroom trở nên chuyên nghiệp chỉ trong 2-4 ngày thi công. Vật liệu Alu ngoài trời có khả năng chống thấm, cách nhiệt tốt và dễ vệ sinh. Khi phối hợp cùng chữ nổi đèn LED và đèn pha chiếu rọi, cửa hàng của bạn sẽ cực kỳ thu hút.'
      },
      {
        id: 'b3',
        category: 'Xu hướng',
        date: '05/12/2026',
        title: 'Top mẫu hộp đèn hút nổi và LED Neon Sign đẹp cho Quán Cafe, Spa năm 2026',
        driveId: '1msNWGPQztOxk2t4fQT1_q1bUvFcmWx_z',
        excerpt: 'Khám phá cách kết hợp hộp đèn hút nổi mica 40x60cm cùng đèn Neon Sign uốn chữ tạo góc check-in hút khách.',
        content: 'Xu hướng bảng hiệu cho Quán Cafe, Trà sữa và Spa hiện nay ưu tiên sự tinh gọn, ánh sáng ấm và khả năng nhận diện từ hai chiều đường. Hộp đèn hút nổi mica 2 mặt đặt vuông góc mặt tiền giúp khách đi xe dễ dàng nhận ra quán, trong khi đèn LED Neon Sign bên trong tạo không gian chụp ảnh ấn tượng.'
      },
      {
        id: 'b4',
        category: 'Kinh nghiệm',
        date: '28/11/2026',
        title: 'Những lưu ý quan trọng về kích thước và ánh sáng khi làm Backdrop Quầy Lễ Tân',
        driveId: '1WlWNV-dv9hnRqgMqlIOzysywYbw08w_6',
        excerpt: 'Cách bố trí tỷ lệ logo, chữ nổi và ánh sáng hắt chân giúp quầy lễ tân văn phòng trở nên chuyên nghiệp và sang trọng.',
        content: 'Backdrop quầy lễ tân là bộ mặt đầu tiên đón tiếp đối tác và khách hàng. Tỷ lệ logo nên chiếm khoảng 1/3 đến 1/2 bề ngang vách nền, đặt ở tầm mắt nhìn tự nhiên. Nên chọn nền đá, gỗ hoặc Alu vân sang trọng kết hợp chữ nổi Inox hoặc Mica hắt sáng chân dịu mắt.'
      }
    ];

    // ==================== RENDER CARD SẢN PHẨM CHUẨN FLATSOME ====================
    function createProductCardHTML(p) {
      const discountPercent = Math.round(((p.oldPrice - p.price) / p.oldPrice) * 100);
      return `
        <article class="bg-white rounded-lg border border-slate-200/90 hover:shadow-md transition flex flex-col h-full overflow-hidden group">
          <!-- Ảnh sản phẩm + % giảm giá chuẩn Flatsome góc trái bên trên -->
          <div class="relative w-full aspect-[4/3] bg-slate-100 overflow-hidden cursor-pointer" onclick="openProductModal('${p.id}')">
            <span class="absolute top-2 left-2 z-10 inline-flex items-center justify-center px-2 py-0.5 rounded-full bg-brand text-white text-[10px] sm:text-[11px] font-bold shadow-sm">
              -${discountPercent}%
            </span>
            <img
              src="https://lh3.googleusercontent.com/d/${p.driveId}"
              alt="${p.name}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
              onerror="handleImgError(this, '${p.driveId}', '${p.name}')"
            />
          </div>

          <!-- Nội dung chữ nhỏ chuẩn Flatsome, không tràn hay mất chữ -->
          <div class="p-2.5 sm:p-3 flex flex-col flex-1 justify-between">
            <div>
              <p class="text-[10px] sm:text-[11px] text-slate-400 leading-tight mb-1 break-words">${p.subCategory}</p>
              <h3
                onclick="openProductModal('${p.id}')"
                class="text-[12px] sm:text-[13px] font-semibold text-slate-800 hover:text-brand leading-snug cursor-pointer break-words"
              >
                ${p.name}
              </h3>
            </div>

            <div class="mt-2 pt-2 border-t border-slate-100">
              <!-- Giá cũ gạch ngang và giá giảm chuẩn Flatsome -->
              <div class="flex flex-wrap items-baseline gap-x-1.5 gap-y-0.5">
                <del class="text-[10.5px] sm:text-[11.5px] text-slate-400 font-normal">${formatVND(p.oldPrice)}</del>
                <ins class="no-underline text-[12px] sm:text-[13.5px] font-bold text-brand">${formatVND(p.price)}<span class="text-[10px] font-normal text-slate-500">${p.unit}</span></ins>
              </div>

              <div class="mt-2 flex items-center gap-1.5">
                <button
                  type="button"
                  onclick="addToCart('${p.id}')"
                  class="flex-1 py-1.5 px-2 rounded bg-brand hover:bg-brand-dark text-white text-[10.5px] sm:text-[11.5px] font-semibold transition text-center"
                >
                  Thêm dự toán
                </button>
                <button
                  type="button"
                  onclick="openProductModal('${p.id}')"
                  class="py-1.5 px-2 rounded border border-slate-200 hover:border-brand text-slate-600 hover:text-brand text-[10.5px] sm:text-[11.5px] font-medium transition"
                >
                  Chi tiết
                </button>
              </div>
            </div>
          </div>
        </article>
      `;
    }

    // ==================== RENDER TẤT CẢ CÁC NHÓM SẢN PHẨM ====================
    function renderAllProductSections() {
      const groups = ['chu-noi', 'hop-den', 'den-led', 'mat-dung', 'nganh-nghe'];
      groups.forEach((grp) => {
        const container = document.getElementById('grid-' + grp);
        if (!container) return;
        const items = PRODUCTS.filter((p) => p.group === grp);
        container.innerHTML = items.map(createProductCardHTML).join('');
      });
    }

    // ==================== RENDER DỰ ÁN ĐÃ LÀM ====================
    function renderProjects() {
      const container = document.getElementById('grid-du-an');
      if (!container) return;
      container.innerHTML = PROJECTS.map((pr) => `
        <article
          onclick="openProjectModal('${pr.id}')"
          class="bg-white rounded-lg border border-slate-200 hover:shadow-md transition overflow-hidden flex flex-col cursor-pointer group"
        >
          <div class="w-full aspect-[4/3] bg-slate-100 overflow-hidden">
            <img
              src="https://lh3.googleusercontent.com/d/${pr.driveId}"
              alt="${pr.name}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
              onerror="handleImgError(this, '${pr.driveId}', '${pr.name}')"
            />
          </div>
          <div class="p-2.5 sm:p-3.5 flex-1 flex flex-col justify-between">
            <div>
              <p class="text-[10px] sm:text-[11px] font-medium text-brand mb-1 break-words">${pr.category}</p>
              <h3 class="text-[12.5px] sm:text-[13.5px] font-bold text-slate-800 group-hover:text-brand leading-snug break-words">${pr.name}</h3>
            </div>
            <p class="text-[11px] text-slate-500 mt-2">Thi công tại ${pr.location}</p>
          </div>
        </article>
      `).join('');
    }

    // ==================== RENDER BÀI VIẾT / TIN TỨC ====================
    function renderBlogPosts(filterCat = 'all') {
      const container = document.getElementById('grid-tin-tuc');
      if (!container) return;
      const list = filterCat === 'all' ? BLOG_POSTS : BLOG_POSTS.filter((b) => b.category === filterCat);
      container.innerHTML = list.map((b) => `
        <article
          onclick="openBlogModal('${b.id}')"
          class="bg-white rounded-lg border border-slate-200 hover:shadow-md transition overflow-hidden flex flex-col cursor-pointer group"
        >
          <div class="relative w-full aspect-[16/10] bg-slate-100 overflow-hidden">
            <img
              src="https://lh3.googleusercontent.com/d/${b.driveId}"
              alt="${b.title}"
              loading="lazy"
              class="w-full h-full object-cover group-hover:scale-105 transition duration-500"
              onerror="handleImgError(this, '${b.driveId}', 'TIN TUC')"
            />
          </div>
          <div class="p-3.5 flex-1 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between text-[11px] text-slate-400 mb-1.5">
                <span class="font-semibold text-brand">${b.category}</span>
                <span>${b.date}</span>
              </div>
              <h3 class="text-[13px] font-bold text-slate-800 group-hover:text-brand leading-snug mb-1.5">${b.title}</h3>
              <p class="text-xs text-slate-500 leading-relaxed">${b.excerpt}</p>
            </div>
            <span class="inline-block mt-3 text-xs font-semibold text-brand">Đọc chi tiết &rarr;</span>
          </div>
        </article>
      `).join('');
    }

    // ==================== SLIDER 2 BANNER TỰ TRƯỢT 3 GIÂY ====================
    let currentSlide = 0;
    let sliderInterval = null;

    function showSlide(index) {
      const slides = document.querySelectorAll('.hero-slide');
      const dots = document.querySelectorAll('.slider-dot');
      if (!slides.length) return;

      currentSlide = (index + slides.length) % slides.length;
      slides.forEach((slide, i) => {
        if (i === currentSlide) {
          slide.classList.remove('opacity-0', 'pointer-events-none', 'z-0');
          slide.classList.add('opacity-100', 'z-10');
        } else {
          slide.classList.remove('opacity-100', 'z-10');
          slide.classList.add('opacity-0', 'pointer-events-none', 'z-0');
        }
      });

      dots.forEach((dot, i) => {
        if (i === currentSlide) {
          dot.classList.remove('w-2.5', 'sm:w-3', 'bg-white/50');
          dot.classList.add('w-6', 'sm:w-8', 'bg-brand-goldLight');
        } else {
          dot.classList.remove('w-6', 'sm:w-8', 'bg-brand-goldLight');
          dot.classList.add('w-2.5', 'sm:w-3', 'bg-white/50');
        }
      });
    }

    function startSliderAutoplay() {
      stopSliderAutoplay();
      // Tự trượt đúng 3 giây (3000ms)
      sliderInterval = setInterval(() => {
        showSlide(currentSlide + 1);
      }, 3000);
    }

    function stopSliderAutoplay() {
      if (sliderInterval) clearInterval(sliderInterval);
    }

    // ==================== GIỎ HÀNG DỰ TOÁN ====================
    let cart = [];

    function updateCartUI() {
      const badge = document.getElementById('cart-count-badge');
      const container = document.getElementById('cart-items-container');
      const totalEl = document.getElementById('cart-total-price');

      const totalQty = cart.reduce((sum, item) => sum + item.qty, 0);
      const totalPrice = cart.reduce((sum, item) => sum + item.price * item.qty, 0);

      if (badge) badge.textContent = totalQty;
      if (totalEl) totalEl.textContent = formatVND(totalPrice);

      if (!container) return;
      if (cart.length === 0) {
        container.innerHTML = '<div class="text-center py-10 text-xs sm:text-sm text-slate-400">Chưa có hạng mục bảng hiệu nào trong giỏ dự toán.</div>';
        return;
      }

      container.innerHTML = cart.map((item) => `
        <div class="flex gap-3 p-2.5 rounded-lg border border-slate-200 bg-white">
          <img
            src="https://lh3.googleusercontent.com/d/${item.driveId}"
            alt="${item.name}"
            class="w-16 h-14 rounded object-cover shrink-0 bg-slate-100"
            onerror="handleImgError(this, '${item.driveId}', 'SP')"
          />
          <div class="flex-1 min-w-0">
            <p class="text-xs font-semibold text-slate-800 leading-snug break-words">${item.name}</p>
            <p class="text-xs font-bold text-brand mt-0.5">${formatVND(item.price)}<span class="text-[10px] font-normal text-slate-500">${item.unit}</span></p>
            <div class="flex items-center justify-between mt-1.5">
              <div class="inline-flex items-center border border-slate-200 rounded">
                <button type="button" onclick="changeCartQty('${item.id}', -1)" class="px-2 py-0.5 text-xs hover:bg-slate-100">-</button>
                <span class="px-2 text-xs font-semibold">${item.qty}</span>
                <button type="button" onclick="changeCartQty('${item.id}', 1)" class="px-2 py-0.5 text-xs hover:bg-slate-100">+</button>
              </div>
              <button type="button" onclick="removeFromCart('${item.id}')" class="text-[11px] text-slate-400 hover:text-brand">Xóa</button>
            </div>
          </div>
        </div>
      `).join('');
    }

    function addToCart(productId) {
      const product = PRODUCTS.find((p) => p.id === productId);
      if (!product) return;
      const existing = cart.find((c) => c.id === productId);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({ ...product, qty: 1 });
      }
      updateCartUI();
      showToast('Đã thêm "' + product.name + '" vào giỏ dự toán');
    }

    function changeCartQty(productId, delta) {
      const item = cart.find((c) => c.id === productId);
      if (!item) return;
      item.qty += delta;
      if (item.qty <= 0) {
        cart = cart.filter((c) => c.id !== productId);
      }
      updateCartUI();
    }

    function removeFromCart(productId) {
      cart = cart.filter((c) => c.id !== productId);
      updateCartUI();
    }

    // ==================== MODAL CHI TIẾT SẢN PHẨM / DỰ ÁN / BÀI VIẾT ====================
    function openDetailModal(htmlContent) {
      const modal = document.getElementById('detail-modal');
      const body = document.getElementById('detail-modal-body');
      if (!modal || !body) return;
      body.innerHTML = htmlContent;
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeDetailModal() {
      const modal = document.getElementById('detail-modal');
      if (!modal) return;
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function openProductModal(productId) {
      const p = PRODUCTS.find((item) => item.id === productId);
      if (!p) return;
      const discount = Math.round(((p.oldPrice - p.price) / p.oldPrice) * 100);
      openDetailModal(`
        <div class="grid grid-cols-1 sm:grid-cols-2 gap-5 items-start">
          <div class="relative rounded-lg overflow-hidden border border-slate-200 aspect-[4/3] bg-slate-100">
            <span class="absolute top-2 left-2 z-10 px-2.5 py-0.5 rounded-full bg-brand text-white text-xs font-bold">-${discount}%</span>
            <img src="https://lh3.googleusercontent.com/d/${p.driveId}" alt="${p.name}" class="w-full h-full object-cover" onerror="handleImgError(this, '${p.driveId}', '${p.name}')" />
          </div>
          <div class="space-y-3">
            <p class="text-xs font-semibold text-brand uppercase">${p.subCategory}</p>
            <h3 class="text-base sm:text-lg font-bold text-slate-900 leading-snug">${p.name}</h3>
            <div class="flex items-baseline gap-2">
              <del class="text-sm text-slate-400">${formatVND(p.oldPrice)}</del>
              <span class="text-lg font-extrabold text-brand">${formatVND(p.price)}</span>
              <span class="text-xs text-slate-500">${p.unit}</span>
            </div>
            <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">${p.desc}</p>
            <ul class="text-xs text-slate-600 space-y-1 bg-slate-50 p-3 rounded-lg border border-slate-200">
              <li>• Khảo sát, đo đạc miễn phí tại Đà Nẵng</li>
              <li>• Thiết kế demo trước khi gia công tại xưởng</li>
              <li>• Bảo hành kỹ thuật và đèn LED dài hạn</li>
            </ul>
            <div class="flex flex-wrap gap-2 pt-1">
              <button type="button" onclick="addToCart('${p.id}'); closeDetailModal();" class="flex-1 py-2.5 px-4 rounded-lg bg-brand hover:bg-brand-dark text-white text-xs sm:text-sm font-bold transition">Thêm vào dự toán</button>
              <a href="tel:0905643734" class="py-2.5 px-4 rounded-lg border border-brand text-brand hover:bg-brand hover:text-white text-xs sm:text-sm font-bold transition">Gọi 0905.643.734</a>
            </div>
          </div>
        </div>
      `);
    }

    function openProjectModal(projectId) {
      const pr = PROJECTS.find((item) => item.id === projectId);
      if (!pr) return;
      openDetailModal(`
        <div class="space-y-4">
          <div class="rounded-lg overflow-hidden border border-slate-200 aspect-[16/10] bg-slate-100">
            <img src="https://lh3.googleusercontent.com/d/${pr.driveId}" alt="${pr.name}" class="w-full h-full object-cover" onerror="handleImgError(this, '${pr.driveId}', '${pr.name}')" />
          </div>
          <div>
            <p class="text-xs font-semibold text-brand uppercase">${pr.category}</p>
            <h3 class="text-lg font-bold text-slate-900 mt-1">${pr.name}</h3>
            <p class="text-xs text-slate-500 mt-0.5">Địa điểm thi công: ${pr.location} • Thực hiện bởi Quảng Cáo Quang Lộc</p>
            <p class="text-sm text-slate-700 leading-relaxed mt-3">${pr.desc}</p>
          </div>
          <div class="flex justify-end gap-2 pt-2">
            <a href="#bao-gia-form" onclick="closeDetailModal()" class="px-4 py-2 rounded-lg bg-brand text-white text-xs sm:text-sm font-bold hover:bg-brand-dark transition">Yêu cầu làm mẫu tương tự</a>
          </div>
        </div>
      `);
    }

    function openBlogModal(blogId) {
      const b = BLOG_POSTS.find((item) => item.id === blogId);
      if (!b) return;
      openDetailModal(`
        <div class="space-y-4">
          <div class="rounded-lg overflow-hidden border border-slate-200 aspect-[16/9] bg-slate-100">
            <img src="https://lh3.googleusercontent.com/d/${b.driveId}" alt="${b.title}" class="w-full h-full object-cover" onerror="handleImgError(this, '${b.driveId}', 'TIN TUC')" />
          </div>
          <div class="flex items-center gap-3 text-xs text-slate-500">
            <span class="font-bold text-brand">${b.category}</span>
            <span>•</span>
            <span>${b.date}</span>
          </div>
          <h3 class="text-lg font-bold text-slate-900 leading-snug">${b.title}</h3>
          <p class="text-sm text-slate-700 leading-relaxed">${b.content}</p>
          <div class="p-3.5 rounded-lg bg-slate-50 border border-slate-200 text-xs text-slate-600">
            Cần tư vấn chi tiết hơn? Liên hệ <strong>Công Ty TNHH Quảng Cáo Quang Lộc</strong> — 92 Tôn Đức Thắng, Hòa Khánh, Đà Nẵng — Hotline/Zalo: <a href="tel:0905643734" class="font-bold text-brand">0905.643.734</a>.
          </div>
        </div>
      `);
    }

    // ==================== KHỞI TẠO SỰ KIỆN KHI TẢI TRANG ====================
    document.addEventListener('DOMContentLoaded', () => {
      try {
        renderAllProductSections();
        renderProjects();
        renderBlogPosts('all');
        updateCartUI();
        showSlide(0);
        startSliderAutoplay();

        // Điều khiển Slider
        document.getElementById('slider-prev')?.addEventListener('click', () => {
          showSlide(currentSlide - 1);
          startSliderAutoplay();
        });
        document.getElementById('slider-next')?.addEventListener('click', () => {
          showSlide(currentSlide + 1);
          startSliderAutoplay();
        });
        document.querySelectorAll('.slider-dot').forEach((dot) => {
          dot.addEventListener('click', () => {
            showSlide(parseInt(dot.getAttribute('data-slide') || '0', 10));
            startSliderAutoplay();
          });
        });

        // Hỗ trợ vuốt ngang trên điện thoại cho Banner Slider
        const sliderEl = document.getElementById('hero-slider');
        let touchStartX = 0;
        sliderEl?.addEventListener('touchstart', (e) => {
          touchStartX = e.changedTouches[0].screenX;
        }, { passive: true });
        sliderEl?.addEventListener('touchend', (e) => {
          const diff = e.changedTouches[0].screenX - touchStartX;
          if (Math.abs(diff) > 40) {
            showSlide(diff > 0 ? currentSlide - 1 : currentSlide + 1);
            startSliderAutoplay();
          }
        }, { passive: true });

        // Mobile Menu Drawer
        const mobileOverlay = document.getElementById('mobile-menu-overlay');
        const mobileDrawer = document.getElementById('mobile-menu-drawer');
        const openMobileMenu = () => {
          mobileOverlay.classList.remove('hidden');
          requestAnimationFrame(() => {
            mobileOverlay.classList.remove('opacity-0');
            mobileDrawer.classList.remove('-translate-x-full');
          });
        };
        const closeMobileMenu = () => {
          mobileOverlay.classList.add('opacity-0');
          mobileDrawer.classList.add('-translate-x-full');
          setTimeout(() => mobileOverlay.classList.add('hidden'), 200);
        };
        document.getElementById('mobile-menu-open')?.addEventListener('click', openMobileMenu);
        document.getElementById('mobile-menu-close')?.addEventListener('click', closeMobileMenu);
        mobileOverlay?.addEventListener('click', closeMobileMenu);
        document.querySelectorAll('.mobile-nav-link').forEach((link) => {
          link.addEventListener('click', closeMobileMenu);
        });

        // Accordion trong Mobile Menu
        document.querySelectorAll('.mobile-acc-btn').forEach((btn) => {
          btn.addEventListener('click', () => {
            const panel = btn.nextElementSibling;
            const icon = btn.querySelector('svg');
            panel?.classList.toggle('hidden');
            icon?.classList.toggle('rotate-180');
          });
        });

        // Cart Drawer
        const cartOverlay = document.getElementById('cart-overlay');
        const cartDrawer = document.getElementById('cart-drawer');
        const openCart = () => {
          cartOverlay.classList.remove('hidden');
          requestAnimationFrame(() => {
            cartOverlay.classList.remove('opacity-0');
            cartDrawer.classList.remove('translate-x-full');
          });
        };
        const closeCart = () => {
          cartOverlay.classList.add('opacity-0');
          cartDrawer.classList.add('translate-x-full');
          setTimeout(() => cartOverlay.classList.add('hidden'), 200);
        };
        document.getElementById('cart-open-btn')?.addEventListener('click', openCart);
        document.getElementById('cart-close-btn')?.addEventListener('click', closeCart);
        cartOverlay?.addEventListener('click', closeCart);
        document.getElementById('cart-checkout-btn')?.addEventListener('click', () => {
          closeCart();
          if (cart.length > 0) {
            const noteField = document.getElementById('q-note');
            if (noteField) {
              noteField.value = 'Yêu cầu báo giá các hạng mục: ' + cart.map((i) => `${i.name} (x${i.qty})`).join(', ');
            }
          }
        });

        // Đóng Modal chi tiết
        document.getElementById('detail-modal-close')?.addEventListener('click', closeDetailModal);
        document.getElementById('detail-modal')?.addEventListener('click', (e) => {
          if (e.target.id === 'detail-modal') closeDetailModal();
        });

        // Lọc bài viết theo danh mục
        document.querySelectorAll('.blog-tab-btn').forEach((btn) => {
          btn.addEventListener('click', () => {
            const cat = btn.getAttribute('data-blog-cat') || 'all';
            document.querySelectorAll('.blog-tab-btn').forEach((b) => {
              const isMatch = b.getAttribute('data-blog-cat') === cat;
              b.classList.toggle('bg-brand', isMatch);
              b.classList.toggle('text-white', isMatch);
              b.classList.toggle('bg-slate-100', !isMatch);
              b.classList.toggle('text-slate-700', !isMatch);
            });
            renderBlogPosts(cat);
          });
        });

        // Tìm kiếm sản phẩm
        const searchForm = document.getElementById('header-search-form');
        const searchInput = document.getElementById('header-search-input');
        const searchSection = document.getElementById('search-results-section');
        const searchGrid = document.getElementById('search-results-grid');
        const searchTitle = document.getElementById('search-results-title');

        searchForm?.addEventListener('submit', (e) => {
          e.preventDefault();
          const keyword = (searchInput?.value || '').trim().toLowerCase();
          if (!keyword) {
            searchSection?.classList.add('hidden');
            return;
          }
          const matched = PRODUCTS.filter(
            (p) =>
              p.name.toLowerCase().includes(keyword) ||
              p.subCategory.toLowerCase().includes(keyword) ||
              p.desc.toLowerCase().includes(keyword)
          );
          searchSection?.classList.remove('hidden');
          if (searchTitle) {
            searchTitle.textContent = `Tìm thấy ${matched.length} sản phẩm cho "${searchInput.value.trim()}"`;
          }
          if (searchGrid) {
            searchGrid.innerHTML = matched.length
              ? matched.map(createProductCardHTML).join('')
              : '<p class="col-span-full text-xs sm:text-sm text-slate-500 py-4">Không tìm thấy sản phẩm phù hợp. Vui lòng thử từ khóa khác như: Mica, Inox, Alu, Hộp đèn, LED, Spa, Cafe...</p>';
          }
          searchSection?.scrollIntoView({ behavior: 'smooth', block: 'start' });
        });

        document.getElementById('clear-search-btn')?.addEventListener('click', () => {
          if (searchInput) searchInput.value = '';
          searchSection?.classList.add('hidden');
        });

        // Xử lý gửi Form Yêu cầu & Báo giá
        const quoteForm = document.getElementById('quote-form');
        const quoteSuccess = document.getElementById('quote-success-box');
        quoteForm?.addEventListener('submit', (e) => {
          e.preventDefault();
          const name = document.getElementById('q-name')?.value.trim();
          const phone = document.getElementById('q-phone')?.value.trim();
          const service = document.getElementById('q-service')?.value;
          if (!name || !phone) {
            showToast('Vui lòng nhập đầy đủ họ tên và số điện thoại.');
            return;
          }
          if (quoteSuccess) {
            quoteSuccess.textContent = `Cảm ơn ${name}! Yêu cầu báo giá "${service}" đã được ghi nhận. Quảng Cáo Quang Lộc sẽ liên hệ lại số ${phone} trong ít phút.`;
            quoteSuccess.classList.remove('hidden');
          }
          showToast('Gửi yêu cầu báo giá thành công!');
          quoteForm.reset();
        });
      } catch (err) {
        console.error('Lỗi khởi tạo giao diện:', err);
      }
    });
  </script>
</body>
</html>
