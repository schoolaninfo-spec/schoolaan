<!DOCTYPE html>
<html lang="ar" dir="rtl" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Privacy Policy - Schoolan | سياسة الخصوصية - سكولان</title>
  <meta name="description" content="سياسة الخصوصية لتطبيق سكولان (Schoolan) - Privacy Policy for Schoolan Mobile App." />

  <!-- Google Fonts: Cairo (Arabic) & Inter (English) with system fallbacks -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Tailwind Configuration for Custom Fonts & Colors -->
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            navy: '#0c1f3d',
            slateText: '#1e293b',
            softBg: '#f8fafc',
          },
          fontFamily: {
            arabic: ['Cairo', 'Tahoma', 'Arial', 'sans-serif'],
            english: ['Inter', '-apple-system', 'BlinkMacSystemFont', 'Segoe UI', 'Roboto', 'sans-serif'],
          },
        },
      },
    };
  </script>
</head>
<body class="bg-softBg text-slateText antialiased selection:bg-blue-100 selection:text-navy">

  <!-- Sticky Top Navigation / Language Jump Bar -->
  <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-200/80 shadow-sm">
    <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
      <!-- Brand / App Name -->
      <div class="flex items-center gap-2.5" dir="ltr">
        <div class="w-9 h-9 rounded-xl bg-navy text-white flex items-center justify-center font-english font-bold text-lg shadow-sm">
          S
        </div>
        <div class="flex flex-col">
          <span class="font-english font-bold text-navy text-base leading-tight tracking-tight">Schoolan</span>
          <span class="font-arabic text-xs text-slate-500 leading-tight">سكولان</span>
        </div>
      </div>

      <!-- Language Jump Links -->
      <nav aria-label="Language Navigation" class="flex items-center gap-2 bg-slate-100 p-1 rounded-xl border border-slate-200/70">
        <a href="#ar" class="px-3.5 py-1.5 rounded-lg text-sm font-arabic font-semibold text-navy bg-white shadow-sm hover:bg-blue-50 transition-colors">
          العربية
        </a>
        <a href="#en" class="px-3.5 py-1.5 rounded-lg text-sm font-english font-medium text-slate-600 hover:text-navy hover:bg-white/80 transition-colors">
          English
        </a>
      </nav>
    </div>
  </header>

  <!-- Main Content Container -->
  <main class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 py-8 sm:py-12 space-y-8 sm:space-y-10">

    <!-- ==================== ARABIC SECTION ==================== -->
    <article id="ar" dir="rtl" lang="ar" class="scroll-mt-24 bg-white rounded-2xl border border-slate-200/90 shadow-sm p-6 sm:p-10 font-arabic">
      <!-- Section Header -->
      <div class="border-b border-slate-100 pb-6 mb-6">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-50 text-navy text-xs font-bold mb-3">
          <span>وثيقة رسمية</span>
          <span class="w-1.5 h-1.5 rounded-full bg-blue-600"></span>
          <span>آخر تحديث: ديسمبر 2026</span>
        </div>
        <h1 class="text-2xl sm:text-3xl font-extrabold text-navy leading-snug">
          سياسة الخصوصية — تطبيق Schoolan (سكولان)
        </h1>
        <p class="mt-4 text-slate-600 text-base sm:text-lg leading-relaxed">
          يحترم تطبيق <strong class="text-navy font-bold">Schoolan</strong> خصوصية الطلاب وأولياء الأمور والمدارس المشتركة في المنصة. توضح هذه السياسة كيفية جمع البيانات واستخدامها وحمايتها.
        </p>
      </div>

      <!-- Policy Clauses -->
      <div class="space-y-7 text-slateText leading-relaxed">
        <!-- Clause 1 -->
        <section>
          <h2 class="text-lg sm:text-xl font-bold text-navy mb-3 flex items-center gap-2.5">
            <span class="w-7 h-7 rounded-lg bg-navy/10 text-navy flex items-center justify-center text-sm font-bold shrink-0">1</span>
            <span>البيانات التي نجمعها</span>
          </h2>
          <ul class="list-disc list-inside space-y-2.5 text-slate-700 pr-2 sm:pr-4 marker:text-navy">
            <li>بيانات تسجيل الدخول المدرسية (كود المدرسة، اسم المستخدم، وكلمة المرور) للتحقق من هوية المستخدم وربطه بمدرسته.</li>
            <li>المعلومات التعليمية المعروضة من قاعدة بيانات المدرسة (اسم الطالب، الصف، الجداول، الدرجات، والتنبيهات).</li>
            <li>رمز إشعارات الجهاز (<span dir="ltr" class="font-english text-sm font-medium text-navy">Push Notification Token</span>) لإرسال التنبيهات المدرسية الفورية فقط.</li>
          </ul>
        </section>

        <!-- Clause 2 -->
        <section>
          <h2 class="text-lg sm:text-xl font-bold text-navy mb-3 flex items-center gap-2.5">
            <span class="w-7 h-7 rounded-lg bg-navy/10 text-navy flex items-center justify-center text-sm font-bold shrink-0">2</span>
            <span>استخدام البيانات ومشاركتها</span>
          </h2>
          <p class="text-slate-700 pr-2 sm:pr-4">
            تُستخدم البيانات حصرياً لتقديم الخدمات التعليمية والتواصل المدرسي. لا يعرض التطبيق أي إعلانات، ولا يبيع أو يشارك بيانات المستخدمين مع أي جهات تسويقية أو أطراف ثالثة خارج نطاق البنية السحابية المؤمّنة (<span dir="ltr" class="font-english text-sm font-medium text-navy">Google Firebase</span>).
          </p>
        </section>

        <!-- Clause 3 -->
        <section>
          <h2 class="text-lg sm:text-xl font-bold text-navy mb-3 flex items-center gap-2.5">
            <span class="w-7 h-7 rounded-lg bg-navy/10 text-navy flex items-center justify-center text-sm font-bold shrink-0">3</span>
            <span>خصوصية الطلاب والأطفال</span>
          </h2>
          <p class="text-slate-700 pr-2 sm:pr-4">
            يُستخدم التطبيق ضمن بيئة مدرسية مغلقة؛ حيث تُدار جميع حسابات الطلاب وتُفعّل حصرياً من قِبل إدارة المدرسة وبموافقة أولياء الأمور، ولا يسمح التطبيق بإنشاء حسابات عامة أو مفتوحة للأطفال.
          </p>
        </section>

        <!-- Clause 4 -->
        <section>
          <h2 class="text-lg sm:text-xl font-bold text-navy mb-3 flex items-center gap-2.5">
            <span class="w-7 h-7 rounded-lg bg-navy/10 text-navy flex items-center justify-center text-sm font-bold shrink-0">4</span>
            <span>أمان البيانات، الاحتفاظ بها، وحذف الحساب</span>
          </h2>
          <p class="text-slate-700 pr-2 sm:pr-4">
            تُشفّر جميع البيانات أثناء النقل عبر بروتوكول <span dir="ltr" class="font-english text-sm font-semibold text-navy">HTTPS</span>. يتم الاحتفاظ بالبيانات طالما كان الحساب نشطاً لدى المدرسة. يتم إنشاء وإدارة وحذف حسابات الطلاب من خلال إدارة المدرسة التابع لها الطالب، كما يمكن طلب حذف الحساب أو البيانات أو الاستفسار عبر البريد الإلكتروني:
            <a href="mailto:haniessam@gmail.com" dir="ltr" class="inline-block font-english font-semibold text-blue-700 hover:text-navy underline decoration-blue-300 underline-offset-4 transition-colors">haniessam@gmail.com</a>.
          </p>
        </section>
      </div>
    </article>

    <!-- ==================== ENGLISH SECTION ==================== -->
    <article id="en" dir="ltr" lang="en" class="scroll-mt-24 bg-white rounded-2xl border border-slate-200/90 shadow-sm p-6 sm:p-10 font-english">
      <!-- Section Header -->
      <div class="border-b border-slate-100 pb-6 mb-6">
        <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-blue-50 text-navy text-xs font-semibold mb-3">
          <span>Official Document</span>
          <span class="w-1.5 h-1.5 rounded-full bg-blue-600"></span>
          <span>Last Updated: December 2026</span>
        </div>
        <h1 class="text-2xl sm:text-3xl font-bold text-navy leading-snug tracking-tight">
          Privacy Policy — Schoolan App
        </h1>
        <p class="mt-4 text-slate-600 text-base sm:text-lg leading-relaxed">
          <strong class="text-navy font-semibold">Schoolan</strong> respects the privacy of students, parents, and participating schools. This policy explains how we collect, use, and protect information.
        </p>
      </div>

      <!-- Policy Clauses -->
      <div class="space-y-7 text-slateText leading-relaxed">
        <!-- Clause 1 -->
        <section>
          <h2 class="text-lg sm:text-xl font-bold text-navy mb-3 flex items-center gap-2.5">
            <span class="w-7 h-7 rounded-lg bg-navy/10 text-navy flex items-center justify-center text-sm font-bold shrink-0">1</span>
            <span>Information We Collect</span>
          </h2>
          <ul class="list-disc list-inside space-y-2.5 text-slate-700 pl-2 sm:pl-4 marker:text-navy">
            <li>School login credentials (school code, username, and password) to authenticate users with their school database.</li>
            <li>Educational records provided by the user's school (student name, grade, schedules, grades, and school announcements).</li>
            <li>Device notification tokens (Push Notification Token) solely to deliver real-time school alerts.</li>
          </ul>
        </section>

        <!-- Clause 2 -->
        <section>
          <h2 class="text-lg sm:text-xl font-bold text-navy mb-3 flex items-center gap-2.5">
            <span class="w-7 h-7 rounded-lg bg-navy/10 text-navy flex items-center justify-center text-sm font-bold shrink-0">2</span>
            <span>How We Use &amp; Share Data</span>
          </h2>
          <p class="text-slate-700 pl-2 sm:pl-4">
            Data is used exclusively to provide school portal features and school communication. Schoolan contains no ads and does not sell or share personal data with third-party advertisers. Data is securely processed using <strong class="text-navy font-medium">Google Firebase</strong> infrastructure.
          </p>
        </section>

        <!-- Clause 3 -->
        <section>
          <h2 class="text-lg sm:text-xl font-bold text-navy mb-3 flex items-center gap-2.5">
            <span class="w-7 h-7 rounded-lg bg-navy/10 text-navy flex items-center justify-center text-sm font-bold shrink-0">3</span>
            <span>Children's &amp; Student Privacy</span>
          </h2>
          <p class="text-slate-700 pl-2 sm:pl-4">
            Schoolan operates exclusively within a closed school environment. Student accounts are provisioned and managed directly by the respective school administration with school/parental authorization, and the app does not allow open public registration.
          </p>
        </section>

        <!-- Clause 4 -->
        <section>
          <h2 class="text-lg sm:text-xl font-bold text-navy mb-3 flex items-center gap-2.5">
            <span class="w-7 h-7 rounded-lg bg-navy/10 text-navy flex items-center justify-center text-sm font-bold shrink-0">4</span>
            <span>Data Security, Retention &amp; Deletion</span>
          </h2>
          <p class="text-slate-700 pl-2 sm:pl-4">
            All data is encrypted in transit via <strong class="text-navy font-medium">HTTPS</strong>. Data is retained only while the student's account remains active with their school. Student accounts are managed by the respective school administration. To request account or data deletion, or for any privacy inquiries, contact us at
            <a href="mailto:haniessam@gmail.com" class="font-semibold text-blue-700 hover:text-navy underline decoration-blue-300 underline-offset-4 transition-colors">haniessam@gmail.com</a>.
          </p>
        </section>
      </div>
    </article>

  </main>

  <!-- Footer -->
  <footer dir="ltr" class="border-t border-slate-200 bg-white mt-8">
    <div class="max-w-4xl mx-auto px-4 sm:px-6 lg:px-8 py-6 text-center text-sm text-slate-500 font-english">
      &copy; 2026 Schoolan. All rights reserved.
    </div>
  </footer>

</body>
</html>
