<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>بنر ساز حرفه‌ای</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://html2canvas.hertzen.com/dist/html2canvas.min.js"></script>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <style>
    @font-face {
      font-family: 'Vazir';
      src: url('https://cdn.fontcdn.ir/Font/Persian/Vazir/Vazir.ttf');
    }
    * {
      font-family: 'Vazir', sans-serif;
    }
    .banner-frame {
      transition: all 0.3s ease;
      overflow: hidden;
    }
    .modal {
      display: none;
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background-color: rgba(0, 0, 0, 0.7);
      z-index: 1000;
      align-items: center;
      justify-content: center;
    }
    .modal-content {
      background-color: white;
      padding: 2rem;
      border-radius: 15px;
      max-width: 90%;
      max-height: 90%;
      overflow-y: auto;
    }
    .tab-content {
      display: none;
    }
    .tab-content.active {
      display: block;
    }
    .saved-banner {
      transition: all 0.3s ease;
      cursor: pointer;
    }
    .saved-banner:hover {
      transform: scale(1.05);
    }
    .frame-1 {
      border: 15px solid #3b82f6;
      border-radius: 5px;
    }
    .frame-2 {
      border: 10px dashed #f59e0b;
    }
    .frame-3 {
      border: 20px double #10b981;
    }
    .frame-4 {
      border: 5px solid #8b5cf6;
      box-shadow: 0 0 20px rgba(139, 92, 246, 0.5);
    }
    .frame-5 {
      border-top: 10px solid #ef4444;
      border-bottom: 10px solid #ef4444;
      background: linear-gradient(to right, rgba(239, 68, 68, 0.1), rgba(239, 68, 68, 0.3));
    }
    .text-effect-1 {
      text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
    }
    .text-effect-2 {
      background: linear-gradient(to right, #f97316, #f43f5e);
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }
    .text-effect-3 {
      letter-spacing: 2px;
      font-weight: bold;
    }
    .text-effect-4 {
      text-shadow: 0 0 10px rgba(255, 255, 255, 0.8), 0 0 20px rgba(255, 255, 255, 0.5);
    }
    #bannerPreview {
      transition: all 0.3s ease;
    }
    .section-title {
      border-right: 4px solid #3b82f6;
      padding-right: 12px;
      margin-bottom: 20px;
    }
    .template-item {
      transition: all 0.3s ease;
    }
    .template-item:hover {
      transform: translateY(-5px);
    }
    .nav-tabs {
      display: flex;
      flex-wrap: wrap;
      border-bottom: 2px solid #e5e7eb;
      margin-bottom: 20px;
    }
    .nav-tab {
      padding: 12px 20px;
      cursor: pointer;
      border-bottom: 3px solid transparent;
      transition: all 0.3s;
    }
    .nav-tab.active {
      border-bottom-color: #3b82f6;
      color: #3b82f6;
      font-weight: bold;
    }
    .nav-tab:hover {
      background-color: #f3f4f6;
    }
  </style>
</head>
<body class="bg-gradient-to-br from-blue-50 via-purple-50 to-pink-50 min-h-screen p-4">
  <div class="container mx-auto max-w-6xl">
    <!-- هدر -->
    <header class="bg-white rounded-2xl shadow-lg p-6 mb-6 flex flex-col md:flex-row justify-between items-center">
      <div>
        <h1 class="text-3xl font-extrabold text-blue-600"><i class="fas fa-image ml-2"></i>بنر ساز حرفه‌ای</h1>
        <p class="text-gray-600 mt-2">ساخت بنرهای زیبا و حرفه‌ای در کمتر از چند دقیقه</p>
      </div>
      <div class="flex gap-2 mt-4 md:mt-0">
        <button id="aboutBtn" class="bg-blue-100 text-blue-700 px-4 py-2 rounded-lg shadow hover:bg-blue-200">
          <i class="fas fa-info-circle ml-2"></i>درباره
        </button>
        <button id="helpBtn" class="bg-green-100 text-green-700 px-4 py-2 rounded-lg shadow hover:bg-green-200">
          <i class="fas fa-question-circle ml-2"></i>راهنما
        </button>
      </div>
    </header>

    <div class="flex flex-col lg:flex-row gap-6">
      <!-- محتوای اصلی -->
      <div class="flex-1">
        <!-- نوار تب‌ها -->
        <div class="bg-white rounded-2xl shadow-lg p-5 mb-6">
          <div class="nav-tabs">
            <div class="nav-tab active" data-tab="design">طراحی بنر</div>
            <div class="nav-tab" data-tab="templates">قالب‌های آماده</div>
            <div class="nav-tab" data-tab="frames">قاب‌ها</div>
            <div class="nav-tab" data-tab="effects">افکت‌ها</div>
            <div class="nav-tab" data-tab="text-options">تنظیمات متن</div>
            <div class="nav-tab" data-tab="saved">بنرهای ذخیره شده</div>
          </div>
          
          <!-- بخش طراحی بنر -->
          <div class="tab-content active" id="design-tab">
            <h2 class="section-title text-xl font-bold"><i class="fas fa-sliders-h ml-2"></i>تنظیمات اصلی بنر</h2>
            
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div>
                <label class="text-sm font-semibold">متن بنر</label>
                <input id="bannerText" type="text" class="mt-1 w-full p-2 border rounded-lg" placeholder="متن خود را وارد کنید" value="بنر نمونه">
              </div>
              <div>
                <label class="text-sm font-semibold">رنگ پس‌زمینه</label>
                <input id="bgColor" type="color" class="mt-1 w-full h-10 border rounded-lg" value="#2563eb">
              </div>
              <div>
                <label class="text-sm font-semibold">تصویر پس‌زمینه</label>
                <input id="bgImage" type="file" accept="image/*" class="mt-1 w-full p-2 border rounded-lg">
              </div>
              <div>
                <label class="text-sm font-semibold">اضافه کردن لوگو</label>
                <input id="logoImage" type="file" accept="image/*" class="mt-1 w-full p-2 border rounded-lg">
              </div>
            </div>
          </div>

          <!-- بخش قالب‌های آماده -->
          <div class="tab-content" id="templates-tab">
            <h2 class="section-title text-xl font-bold"><i class="fas fa-clone ml-2"></i>قالب‌های آماده</h2>
            <p class="text-gray-600 mb-4">برای استفاده از یک قالب، روی آن کلیک کنید</p>
            
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div class="template-item bg-blue-50 p-4 rounded-lg cursor-pointer" data-template="template1">
                <div class="h-40 bg-gradient-to-r from-blue-500 to-blue-700 rounded-lg flex items-center justify-center text-white text-xl font-bold">
                  قالب آبی
                </div>
                <p class="text-center mt-2">قالب ساده آبی</p>
              </div>
              
              <div class="template-item bg-red-50 p-4 rounded-lg cursor-pointer" data-template="template2">
                <div class="h-40 bg-gradient-to-r from-red-500 to-red-700 rounded-lg flex items-center justify-center text-white text-xl font-bold">
                  قالب قرمز
                </div>
                <p class="text-center mt-2">قالب گرادینت قرمز</p>
              </div>
              
              <div class="template-item bg-green-50 p-4 rounded-lg cursor-pointer" data-template="template3">
                <div class="h-40 bg-gradient-to-r from-green-500 to-green-700 rounded-lg flex items-center justify-center text-white text-xl font-bold">
                  قالب سبز
                </div>
                <p class="text-center mt-2">قالب سبز روشن</p>
              </div>
              
              <div class="template-item bg-purple-50 p-4 rounded-lg cursor-pointer" data-template="template4">
                <div class="h-40 bg-gradient-to-r from-purple-500 to-purple-700 rounded-lg flex items-center justify-center text-white text-xl font-bold">
                  قالب بنفش
                </div>
                <p class="text-center mt-2">قالب بنفش مدرن</p>
              </div>
            </div>
          </div>

          <!-- بخش قاب‌ها -->
          <div class="tab-content" id="frames-tab">
            <h2 class="section-title text-xl font-bold"><i class="fas fa-border-all ml-2"></i>انتخاب قاب</h2>
            <p class="text-gray-600 mb-4">یک قاب برای بنر خود انتخاب کنید</p>
            
            <div class="grid grid-cols-2 md:grid-cols-3 gap-4">
              <div class="frame-option border-2 border-gray-200 p-2 rounded-lg cursor-pointer" data-frame="none">
                <div class="h-20 bg-gray-100 rounded flex items-center justify-center">بدون قاب</div>
              </div>
              <div class="frame-option border-2 border-gray-200 p-2 rounded-lg cursor-pointer" data-frame="frame-1">
                <div class="h-20 bg-gray-100 rounded frame-1 flex items-center justify-center">قاب 1</div>
              </div>
              <div class="frame-option border-2 border-gray-200 p-2 rounded-lg cursor-pointer" data-frame="frame-2">
                <div class="h-20 bg-gray-100 rounded frame-2 flex items-center justify-center">قاب 2</div>
              </div>
              <div class="frame-option border-2 border-gray-200 p-2 rounded-lg cursor-pointer" data-frame="frame-3">
                <div class="h-20 bg-gray-100 rounded frame-3 flex items-center justify-center">قاب 3</div>
              </div>
              <div class="frame-option border-2 border-gray-200 p-2 rounded-lg cursor-pointer" data-frame="frame-4">
                <div class="h-20 bg-gray-100 rounded frame-4 flex items-center justify-center">قاب 4</div>
              </div>
              <div class="frame-option border-2 border-gray-200 p-2 rounded-lg cursor-pointer" data-frame="frame-5">
                <div class="h-20 bg-gray-100 rounded frame-5 flex items-center justify-center">قاب 5</div>
              </div>
            </div>
          </div>

          <!-- بخش افکت‌ها -->
          <div class="tab-content" id="effects-tab">
            <h2 class="section-title text-xl font-bold"><i class="fas fa-magic ml-2"></i>افکت‌های متنی</h2>
            <p class="text-gray-600 mb-4">یک افکت برای متن بنر خود انتخاب کنید</p>
            
            <div class="grid grid-cols-2 md:grid-cols-4 gap-4">
              <div class="effect-option border-2 border-gray-200 p-2 rounded-lg cursor-pointer" data-effect="none">
                <div class="h-16 bg-gray-100 rounded flex items-center justify-center">بدون افکت</div>
              </div>
              <div class="effect-option border-2 border-gray-200 p-2 rounded-lg cursor-pointer" data-effect="text-effect-1">
                <div class="h-16 bg-gray-100 rounded flex items-center justify-center text-effect-1">سایه دار</div>
              </div>
              <div class="effect-option border-2 border-gray-200 p-2 rounded-lg cursor-pointer" data-effect="text-effect-2">
                <div class="h-16 bg-gray-100 rounded flex items-center justify-center text-effect-2">گرادینت</div>
              </div>
              <div class="effect-option border-2 border-gray-200 p-2 rounded-lg cursor-pointer" data-effect="text-effect-3">
                <div class="h-16 bg-gray-100 rounded flex items-center justify-center text-effect-3">ضخیم</div>
              </div>
              <div class="effect-option border-2 border-gray-200 p-2 rounded-lg cursor-pointer" data-effect="text-effect-4">
                <div class="h-16 bg-gray-100 rounded flex items-center justify-center text-effect-4">نئون</div>
              </div>
            </div>
          </div>

          <!-- بخش تنظیمات متن -->
          <div class="tab-content" id="text-options-tab">
            <h2 class="section-title text-xl font-bold"><i class="fas fa-font ml-2"></i>تنظیمات متن</h2>
            
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div>
                <label class="text-sm font-semibold">رنگ متن</label>
                <input id="textColor" type="color" class="mt-1 w-full h-10 border rounded-lg" value="#ffffff">
              </div>
              <div>
                <label class="text-sm font-semibold">اندازه فونت</label>
                <div class="flex items-center mt-1">
                  <input id="fontSize" type="range" min="10" max="100" value="24" class="w-full">
                  <span id="fontSizeValue" class="ml-2 w-10 text-center">24px</span>
                </div>
              </div>
              <div>
                <label class="text-sm font-semibold">نوع فونت</label>
                <select id="fontFamily" class="mt-1 w-full p-2 border rounded-lg">
                  <option value="Vazir">وزیر</option>
                  <option value="Arial">Arial</option>
                  <option value="Tahoma">Tahoma</option>
                  <option value="Georgia">Georgia</option>
                </select>
              </div>
              <div>
                <label class="text-sm font-semibold">تراز متن</label>
                <select id="textAlign" class="mt-1 w-full p-2 border rounded-lg">
                  <option value="center">وسط</option>
                  <option value="right">راست</option>
                  <option value="left">چپ</option>
                </select>
              </div>
            </div>
          </div>

          <!-- بخش بنرهای ذخیره شده -->
          <div class="tab-content" id="saved-tab">
            <h2 class="section-title text-xl font-bold"><i class="fas fa-save ml-2"></i>بنرهای ذخیره شده شما</h2>
            <div id="userBannersList" class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <p class="text-gray-500 text-center py-4">هیچ بنری ذخیره نکرده‌اید</p>
            </div>
          </div>
        </div>

        <!-- پیش نمایش بنر -->
        <div class="bg-white rounded-2xl shadow-lg p-6">
          <h2 class="section-title text-xl font-bold"><i class="fas fa-eye ml-2"></i>پیش نمایش بنر</h2>
          <div id="bannerPreview" class="w-full h-64 flex items-center justify-center text-center rounded-xl overflow-hidden relative" style="background-color: #2563eb; color: #ffffff; font-family: Vazir; font-size: 24px;">
            بنر نمونه
            <img id="logoPreview" class="absolute top-4 left-4 w-12 h-12 hidden" src="" alt="لوگو">
          </div>
          
          <div class="flex flex-wrap gap-2 mt-4">
            <button id="downloadBtn" class="flex-1 bg-blue-600 text-white font-bold p-3 rounded-xl shadow-lg hover:bg-blue-700 transition">
              <i class="fas fa-download ml-2"></i>دانلود بنر
            </button>
            <button id="saveBannerBtn" class="flex-1 bg-green-600 text-white font-bold p-3 rounded-xl shadow-lg hover:bg-green-700 transition">
              <i class="fas fa-save ml-2"></i>ذخیره بنر
            </button>
            <button id="resetBannerBtn" class="flex-1 bg-red-600 text-white font-bold p-3 rounded-xl shadow-lg hover:bg-red-700 transition">
              <i class="fas fa-trash-alt ml-2"></i>بازنشانی
            </button>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- مودال درباره -->
  <div id="aboutModal" class="modal">
    <div class="modal-content">
      <h2 class="text-xl font-bold mb-4">درباره برنامه</h2>
      <p class="text-gray-700 mb-2">ایمیل: mahdishamiahar@gmail.com</p>
      <p class="text-gray-700 mb-2">توسعه‌دهنده: مهدی شامی</p>
      <p class="text-gray-700 mb-4">شماره: 09142500486</p>
      <button id="closeAboutModal" class="w-full bg-blue-100 text-blue-800 p-2 rounded-lg hover:bg-blue-200">بستن</button>
    </div>
  </div>

  <!-- مودال راهنما -->
  <div id="helpModal" class="modal">
    <div class="modal-content">
      <h2 class="text-xl font-bold mb-4">راهنمای استفاده</h2>
      <ul class="list-disc pr-4 text-gray-700 space-y-2">
        <li>برای تغییر متن بنر، در قسمت "متن بنر" متن مورد نظر خود را وارد کنید.</li>
        <li>برای تغییر رنگ پس‌زمینه، از انتخابگر رنگ استفاده کنید.</li>
        <li>برای اضافه کردن تصویر پس‌زمینه، از دکمه "انتخاب فایل" استفاده کنید.</li>
        <li>از تب‌های مختلف برای دسترسی به قاب‌ها، افکت‌ها و گالری استفاده کنید.</li>
        <li>برای ذخیره بنر، روی دکمه "ذخیره بنر" کلیک کنید.</li>
        <li>برای دانلود بنر نهایی، روی دکمه "دانلود بنر" کلیک کنید.</li>
      </ul>
      <button id="closeHelpModal" class="w-full bg-blue-100 text-blue-800 p-2 rounded-lg mt-4 hover:bg-blue-200">بستن</button>
    </div>
  </div>

  <script>
    // عناصر DOM
    const bannerText = document.getElementById('bannerText');
    const bgColor = document.getElementById('bgColor');
    const bgImage = document.getElementById('bgImage');
    const textColor = document.getElementById('textColor');
    const fontSize = document.getElementById('fontSize');
    const fontSizeValue = document.getElementById('fontSizeValue');
    const fontFamily = document.getElementById('fontFamily');
    const textAlign = document.getElementById('textAlign');
    const logoImage = document.getElementById('logoImage');
    const bannerPreview = document.getElementById('bannerPreview');
    const logoPreview = document.getElementById('logoPreview');
    const downloadBtn = document.getElementById('downloadBtn');
    const saveBannerBtn = document.getElementById('saveBannerBtn');
    const resetBannerBtn = document.getElementById('resetBannerBtn');
    const aboutBtn = document.getElementById('aboutBtn');
    const helpBtn = document.getElementById('helpBtn');
    const aboutModal = document.getElementById('aboutModal');
    const helpModal = document.getElementById('helpModal');
    const closeAboutModal = document.getElementById('closeAboutModal');
    const closeHelpModal = document.getElementById('closeHelpModal');
    const navTabs = document.querySelectorAll('.nav-tab');
    const tabContents = document.querySelectorAll('.tab-content');
    const frameOptions = document.querySelectorAll('.frame-option');
    const effectOptions = document.querySelectorAll('.effect-option');
    const templateItems = document.querySelectorAll('.template-item');
    const userBannersList = document.getElementById('userBannersList');

    // مقداردهی اولیه
    let currentFrame = 'none';
    let currentEffect = 'none';
    let userBanners = JSON.parse(localStorage.getItem('userBanners')) || [];

    // نمایش اندازه فونت
    fontSizeValue.textContent = `${fontSize.value}px`;

    // به روزرسانی بنر
    function updateBanner() {
      bannerPreview.textContent = bannerText.value;
      bannerPreview.style.backgroundColor = bgColor.value;
      bannerPreview.style.color = textColor.value;
      bannerPreview.style.fontSize = `${fontSize.value}px`;
      bannerPreview.style.fontFamily = fontFamily.value;
      bannerPreview.style.textAlign = textAlign.value;
      
      // اعمال قاب انتخاب شده
      frameOptions.forEach(option => {
        bannerPreview.classList.remove(option.dataset.frame);
      });
      if (currentFrame !== 'none') {
        bannerPreview.classList.add(currentFrame);
      }
      
      // اعمال افکت انتخاب شده
      effectOptions.forEach(option => {
        bannerPreview.classList.remove(option.dataset.effect);
      });
      if (currentEffect !== 'none') {
        bannerPreview.classList.add(currentEffect);
      }
    }

    // تغییر تب‌ها
    navTabs.forEach(tab => {
      tab.addEventListener('click', () => {
        const tabId = `${tab.dataset.tab}-tab`;
        
        // غیرفعال کردن همه تب‌ها
        navTabs.forEach(t => t.classList.remove('active'));
        tabContents.forEach(content => content.classList.remove('active'));
        
        // فعال کردن تب انتخاب شده
        tab.classList.add('active');
        document.getElementById(tabId).classList.add('active');
      });
    });

    // انتخاب قاب
    frameOptions.forEach(option => {
      option.addEventListener('click', () => {
        currentFrame = option.dataset.frame;
        updateBanner();
      });
    });

    // انتخاب افکت
    effectOptions.forEach(option => {
      option.addEventListener('click', () => {
        currentEffect = option.dataset.effect;
        updateBanner();
      });
    });

    // انتخاب قالب
    templateItems.forEach(item => {
      item.addEventListener('click', () => {
        const template = item.dataset.template;
        let bannerData = {};
        
        switch(template) {
          case 'template1':
            bannerData = {
              text: 'قالب آبی',
              bgColor: '#3b82f6',
              textColor: '#ffffff',
              fontSize: 28,
              fontFamily: 'Vazir',
              textAlign: 'center',
              frame: 'frame-1',
              effect: 'text-effect-1'
            };
            break;
          case 'template2':
            bannerData = {
              text: 'قالب قرمز',
              bgColor: '#ef4444',
              textColor: '#ffffff',
              fontSize: 32,
              fontFamily: 'Vazir',
              textAlign: 'center',
              frame: 'frame-2',
              effect: 'text-effect-3'
            };
            break;
          case 'template3':
            bannerData = {
              text: 'قالب سبز',
              bgColor: '#10b981',
              textColor: '#ffffff',
              fontSize: 26,
              fontFamily: 'Vazir',
              textAlign: 'center',
              frame: 'frame-4',
              effect: 'text-effect-4'
            };
            break;
          case 'template4':
            bannerData = {
              text: 'قالب بنفش',
              bgColor: '#8b5cf6',
              textColor: '#ffffff',
              fontSize: 30,
              fontFamily: 'Vazir',
              textAlign: 'center',
              frame: 'frame-3',
              effect: 'text-effect-2'
            };
            break;
        }
        
        loadBanner(bannerData);
        alert(`قالب "${item.querySelector('p').textContent}" با موفقیت اعمال شد!`);
      });
    });

    // رویدادهای ورودی
    bannerText.addEventListener('input', updateBanner);
    bgColor.addEventListener('input', updateBanner);
    textColor.addEventListener('input', updateBanner);
    fontSize.addEventListener('input', () => {
      fontSizeValue.textContent = `${fontSize.value}px`;
      updateBanner();
    });
    fontFamily.addEventListener('change', updateBanner);
    textAlign.addEventListener('change', updateBanner);

    bgImage.addEventListener('change', function () {
      const file = bgImage.files[0];
      if (file) {
        const reader = new FileReader();
        reader.onload = function (e) {
          bannerPreview.style.backgroundImage = `url('${e.target.result}')`;
        };
        reader.readAsDataURL(file);
      } else {
        bannerPreview.style.backgroundImage = '';
      }
    });

    logoImage.addEventListener('change', function () {
      const file = logoImage.files[0];
      if (file) {
        const reader = new FileReader();
        reader.onload = function (e) {
          logoPreview.src = e.target.result;
          logoPreview.classList.remove('hidden');
        };
        reader.readAsDataURL(file);
      } else {
        logoPreview.src = '';
        logoPreview.classList.add('hidden');
      }
    });

    // دانلود بنر
    downloadBtn.addEventListener('click', function () {
      html2canvas(bannerPreview).then(canvas => {
        const link = document.createElement('a');
        link.download = 'banner.png';
        link.href = canvas.toDataURL('image/png');
        link.click();
      });
    });

    // ذخیره بنر
    saveBannerBtn.addEventListener('click', function() {
      const bannerData = {
        text: bannerText.value,
        bgColor: bgColor.value,
        textColor: textColor.value,
        fontSize: fontSize.value,
        fontFamily: fontFamily.value,
        textAlign: textAlign.value,
        frame: currentFrame,
        effect: currentEffect,
        bgImage: bannerPreview.style.backgroundImage || '',
        logo: logoPreview.src || '',
        timestamp: new Date().toLocaleString('fa-IR')
      };
      
      userBanners.push(bannerData);
      localStorage.setItem('userBanners', JSON.stringify(userBanners));
      alert('بنر با موفقیت ذخیره شد!');
      updateUserBannersList();
    });

    // بارگذاری بنرهای ذخیره شده
    function updateUserBannersList() {
      if (userBanners.length === 0) {
        userBannersList.innerHTML = '<p class="text-gray-500 text-center py-4">هیچ بنری ذخیره نکرده‌اید</p>';
        return;
      }
      
      userBannersList.innerHTML = '';
      userBanners.forEach((banner, index) => {
        const bannerEl = document.createElement('div');
        bannerEl.className = 'saved-banner bg-gray-100 p-4 rounded-lg';
        bannerEl.innerHTML = `
          <div class="h-32 rounded-lg flex items-center justify-center text-white text-xl font-bold" style="background-color: ${banner.bgColor}; color: ${banner.textColor}; font-family: ${banner.fontFamily}; font-size: ${banner.fontSize}px; text-align: ${banner.textAlign}; background-image: ${banner.bgImage}">
            ${banner.text}
            ${banner.logo ? `<img src="${banner.logo}" class="absolute top-2 left-2 w-10 h-10">` : ''}
          </div>
          <p class="text-center mt-2">ذخیره شده در: ${banner.timestamp}</p>
          <div class="flex gap-2 mt-2">
            <button class="load-banner-btn bg-blue-500 text-white p-1 rounded flex-1" data-index="${index}">بارگذاری</button>
            <button class="delete-banner-btn bg-red-500 text-white p-1 rounded flex-1" data-index="${index}">حذف</button>
          </div>
        `;
        userBannersList.appendChild(bannerEl);
      });
      
      // اضافه کردن رویداد به دکمه‌های بارگذاری و حذف
      document.querySelectorAll('.load-banner-btn').forEach(btn => {
        btn.addEventListener('click', (e) => {
          const index = e.target.dataset.index;
          loadBanner(userBanners[index]);
        });
      });
      
      document.querySelectorAll('.delete-banner-btn').forEach(btn => {
        btn.addEventListener('click', (e) => {
          const index = e.target.dataset.index;
          userBanners.splice(index, 1);
          localStorage.setItem('userBanners', JSON.stringify(userBanners));
          updateUserBannersList();
        });
      });
    }

    // بارگذاری بنر
    function loadBanner(bannerData) {
      bannerText.value = bannerData.text;
      bgColor.value = bannerData.bgColor;
      textColor.value = bannerData.textColor;
      fontSize.value = bannerData.fontSize;
      fontSizeValue.textContent = `${bannerData.fontSize}px`;
      fontFamily.value = bannerData.fontFamily;
      textAlign.value = bannerData.textAlign;
      currentFrame = bannerData.frame;
      currentEffect = bannerData.effect;
      bannerPreview.style.backgroundImage = bannerData.bgImage;
      
      if (bannerData.logo) {
        logoPreview.src = bannerData.logo;
        logoPreview.classList.remove('hidden');
      } else {
        logoPreview.src = '';
        logoPreview.classList.add('hidden');
      }
      
      updateBanner();
    }

    // بازنشانی بنر
    resetBannerBtn.addEventListener('click', function() {
      if (confirm('آیا از بازنشانی بنر اطمینان دارید؟')) {
        bannerText.value = 'بنر نمونه';
        bgColor.value = '#2563eb';
        textColor.value = '#ffffff';
        fontSize.value = 24;
        fontSizeValue.textContent = '24px';
        fontFamily.value = 'Vazir';
        textAlign.value = 'center';
        bgImage.value = '';
        logoImage.value = '';
        bannerPreview.style.backgroundImage = '';
        logoPreview.src = '';
        logoPreview.classList.add('hidden');
        currentFrame = 'none';
        currentEffect = 'none';
        
        // حذف کلاس‌های قاب و افکت
        frameOptions.forEach(option => {
          bannerPreview.classList.remove(option.dataset.frame);
        });
        effectOptions.forEach(option => {
          bannerPreview.classList.remove(option.dataset.effect);
        });
        
        updateBanner();
      }
    });

    // مودال درباره
    aboutBtn.addEventListener('click', () => aboutModal.style.display = 'flex');
    closeAboutModal.addEventListener('click', () => aboutModal.style.display = 'none');

    // مودال راهنما
    helpBtn.addEventListener('click', () => helpModal.style.display = 'flex');
    closeHelpModal.addEventListener('click', () => helpModal.style.display = 'none');

    // بستن مودال با کلیک خارج از آن
    window.addEventListener('click', (e) => {
      if (e.target === aboutModal) aboutModal.style.display = 'none';
      if (e.target === helpModal) helpModal.style.display = 'none';
    });

    // مقداردهی اولیه
    window.addEventListener('DOMContentLoaded', () => {
      updateBanner();
      updateUserBannersList();
    });
  </script>
</body>
</html>
