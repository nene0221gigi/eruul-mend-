<!doctype html>
<html lang="mn">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta
      name="description"
      content="Хүүхдүүдэд зориулсан эрүүл мэндийн хөгжилтэй аялал."
    />
    <title>Эрүүл Мэндийн Супер Баатар</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
      @import url("https://fonts.googleapis.com/css2?family=Nunito:wght@400;600;700;800;900&display=swap");

      body {
        font-family: "Nunito", "Arial", sans-serif;
      }

      .hero-pattern {
        background-image: radial-gradient(
          circle,
          rgba(255, 255, 255, 0.3) 2px,
          transparent 2px
        );
        background-size: 30px 30px;
      }

      .mascot-float {
        animation: mascot-bob 3s ease-in-out infinite;
      }

      @keyframes mascot-bob {
        0%,
        100% {
          transform: translateY(0);
        }
        50% {
          transform: translateY(-8px);
        }
      }

      @media (prefers-reduced-motion: reduce) {
        .mascot-float {
          animation: none;
        }
      }
    </style>
  </head>
  <body class="min-h-screen bg-sky-50 text-slate-800 antialiased">
    <header class="px-5 py-5 sm:px-8">
      <nav
        aria-label="Үндсэн цэс"
        class="mx-auto flex max-w-6xl items-center justify-between rounded-2xl bg-white px-5 py-4 shadow-sm sm:px-7"
      >
        <a
          href="#эхлэл"
          class="flex items-center gap-2 text-lg font-black text-sky-600 sm:text-xl"
        >
          <span aria-hidden="true" class="text-2xl">🦸</span>
          <span>Супер Баатар</span>
        </a>
        <div class="flex items-center gap-4 text-sm font-bold sm:gap-8 sm:text-base">
          <a class="transition hover:text-sky-600" href="#зуршил">Зуршил</a>
          <a class="transition hover:text-sky-600" href="#зөвлөгөө">Зөвлөгөө</a>
          <a class="transition hover:text-sky-600" href="#видео">Видео</a>
        </div>
      </nav>
    </header>

    <main id="эхлэл" class="px-5 pb-10 pt-5 sm:px-8 sm:pt-8">
      <section
        aria-labelledby="hero-title"
        class="hero-pattern relative mx-auto flex max-w-6xl flex-col items-center overflow-hidden rounded-[2rem] bg-sky-500 px-6 py-16 text-center shadow-xl shadow-sky-200 sm:px-12 sm:py-24 lg:flex-row lg:justify-between lg:gap-10 lg:px-16 lg:py-20 lg:text-left"
      >
        <span
          aria-hidden="true"
          class="absolute left-[8%] top-12 rotate-[-15deg] text-5xl sm:text-6xl"
          >⭐</span
        >
        <span
          aria-hidden="true"
          class="absolute right-[9%] top-20 rotate-12 text-4xl sm:text-5xl"
          >☀️</span
        >
        <span
          aria-hidden="true"
          class="absolute bottom-10 left-[13%] -rotate-12 text-4xl sm:text-5xl"
          >💚</span
        >
        <span
          aria-hidden="true"
          class="absolute bottom-12 right-[12%] rotate-12 text-5xl sm:text-6xl"
          >🦸</span
        >

        <div class="mascot-float relative z-10 order-1 mb-8 flex justify-center lg:order-2 lg:mb-0 lg:shrink-0">
          <div
            class="relative flex size-40 items-center justify-center rounded-full border-4 border-white/60 bg-white/25 shadow-inner sm:size-52"
          >
            <span aria-hidden="true" class="text-8xl drop-shadow-md sm:text-9xl">🐙</span>
            <span
              aria-hidden="true"
              class="absolute right-2 top-1 text-3xl sm:-right-1 sm:top-2 sm:text-4xl"
              >✨</span
            >
            <span
              aria-hidden="true"
              class="absolute bottom-3 left-2 text-2xl sm:-left-1 sm:bottom-5 sm:text-3xl"
              >💖</span
            >
          </div>
          <span
            class="absolute -bottom-3 rounded-full bg-yellow-300 px-4 py-2 text-sm font-black text-yellow-950 shadow-md sm:text-base"
          >
            Сайн уу, баатар аа!
          </span>
        </div>

        <div class="relative z-10 order-2 w-full max-w-3xl lg:order-1 lg:max-w-2xl">
          <span
            class="mb-6 inline-flex rounded-full bg-yellow-300 px-5 py-2 text-sm font-extrabold text-yellow-950 shadow-sm sm:text-base"
          >
            Эрүүл, хүчтэй, аз жаргалтай!
          </span>
          <h1
            id="hero-title"
            class="text-4xl font-black leading-tight tracking-tight text-white drop-shadow-sm sm:text-6xl"
          >
            Эрүүл Мэндийн Супер Баатар Болцгооё!
          </h1>
          <p class="mx-auto mt-6 max-w-2xl text-lg font-semibold leading-relaxed text-sky-50 sm:text-xl lg:mx-0">
            Сайн зуршилтай болж, өдөр бүр инээмсэглэн, эрүүл өсөх хөгжилтэй аялалдаа надтай нэгдээрэй!
          </p>
          <a
            href="#зуршил"
            class="mt-9 inline-flex items-center gap-2 rounded-full bg-lime-400 px-8 py-4 text-lg font-black text-green-950 shadow-lg shadow-sky-700/20 transition hover:-translate-y-1 hover:bg-lime-300 focus:outline-none focus:ring-4 focus:ring-yellow-300"
          >
            Аяллаа эхлүүлэх
            <span aria-hidden="true">🚀</span>
          </a>
        </div>
      </section>

      <section
        id="зуршил"
        aria-labelledby="challenge-title"
        class="mx-auto mt-10 max-w-6xl rounded-[2rem] bg-white p-6 shadow-lg shadow-sky-100 sm:mt-14 sm:p-10"
      >
        <div class="mx-auto max-w-3xl">
          <div class="text-center">
            <span aria-hidden="true" class="text-4xl">⚡</span>
            <h2
              id="challenge-title"
              class="mt-2 text-3xl font-black text-sky-700 sm:text-4xl"
            >
              Миний Өдөр Тутмын Сорилт
            </h2>
            <p class="mt-3 font-semibold text-slate-600">
              Сорилт бүрээ биелүүлж, супер хүчээ цэнэглээрэй!
            </p>
          </div>

          <div class="mt-8 rounded-2xl bg-sky-50 p-5 sm:p-6">
            <div class="mb-3 flex flex-wrap items-center justify-between gap-3">
              <span class="font-extrabold text-sky-900">Супер баатрын эрч хүч</span>
              <span
                id="hero-level"
                class="rounded-full bg-yellow-300 px-4 py-2 text-sm font-black text-yellow-950"
                aria-live="polite"
              >
                Түвшин 1: Шинэ Баатар
              </span>
            </div>
            <div
              id="energy-progress"
              class="h-5 overflow-hidden rounded-full bg-sky-100"
              role="progressbar"
              aria-label="Супер баатрын эрч хүч"
              aria-valuemin="0"
              aria-valuemax="100"
              aria-valuenow="0"
            >
              <div
                id="energy-bar"
                class="h-full w-0 rounded-full bg-gradient-to-r from-lime-400 to-green-500 transition-all duration-700 ease-out"
              ></div>
            </div>
            <div class="mt-2 flex items-center justify-between text-sm font-bold text-slate-600">
              <span id="energy-value">0%</span>
              <span id="score-value" aria-live="polite">Өнөөдрийн XP: 0</span>
              <span>100%</span>
            </div>
          </div>
          <div class="mt-4 grid grid-cols-2 gap-3">
            <div class="rounded-2xl bg-yellow-100 p-4 text-center">
              <p class="font-extrabold text-yellow-950">✨ Нийт XP</p>
              <p id="total-xp" class="mt-1 text-2xl font-black text-yellow-950">
                0 XP
              </p>
              <p class="mt-1 text-xs font-semibold text-yellow-900">
                Дадал бүрт өдөрт нэг удаа +10 XP
              </p>
            </div>
            <div class="rounded-2xl bg-orange-100 p-4 text-center">
              <p class="font-extrabold text-orange-950">🔥 Өдөр дараалсан амжилт</p>
              <p id="streak-value" class="mt-1 text-2xl font-black text-orange-950">
                0 өдөр
              </p>
              <p class="mt-1 text-xs font-semibold text-orange-900">
                Бүх сорилтоо дуусгаж дараалсан өдрөө нэмээрэй!
              </p>
            </div>
          </div>

          <fieldset class="mt-7 space-y-3">
            <legend class="mb-4 text-lg font-black text-slate-800">
              Өнөөдрийн сорилтууд
            </legend>
            <label
              class="flex cursor-pointer items-start gap-4 rounded-2xl border-2 border-sky-100 p-4 font-semibold transition hover:border-sky-300 hover:bg-sky-50"
            >
              <input
                class="challenge-checkbox mt-1 size-5 shrink-0 accent-green-500"
                type="checkbox"
              />
              <span>Өнөөдөр 5 төрлийн ногоо, жимс идсэн</span>
            </label>
            <label
              class="flex cursor-pointer items-start gap-4 rounded-2xl border-2 border-sky-100 p-4 font-semibold transition hover:border-sky-300 hover:bg-sky-50"
            >
              <input
                class="challenge-checkbox mt-1 size-5 shrink-0 accent-green-500"
                type="checkbox"
              />
              <span>Хэт халуун биш, бүлээн цай/ус уусан</span>
            </label>
            <label
              class="flex cursor-pointer items-start gap-4 rounded-2xl border-2 border-sky-100 p-4 font-semibold transition hover:border-sky-300 hover:bg-sky-50"
            >
              <input
                class="challenge-checkbox mt-1 size-5 shrink-0 accent-green-500"
                type="checkbox"
              />
              <span>Дэлгэцийн цагаа 2 цагаас бага байлгасан</span>
            </label>
            <label
              class="flex cursor-pointer items-start gap-4 rounded-2xl border-2 border-sky-100 p-4 font-semibold transition hover:border-sky-300 hover:bg-sky-50"
            >
              <input
                class="challenge-checkbox mt-1 size-5 shrink-0 accent-green-500"
                type="checkbox"
              />
              <span>Гадаа утаатай үед маск зүүсэн</span>
            </label>
            <label
              class="flex cursor-pointer items-start gap-4 rounded-2xl border-2 border-sky-100 p-4 font-semibold transition hover:border-sky-300 hover:bg-sky-50"
            >
              <input
                class="challenge-checkbox mt-1 size-5 shrink-0 accent-green-500"
                type="checkbox"
              />
              <span>30 минут идэвхтэй хөдөлгөөн хийсэн</span>
            </label>
            <label
              class="flex cursor-pointer items-start gap-4 rounded-2xl border-2 border-sky-100 p-4 font-semibold transition hover:border-sky-300 hover:bg-sky-50"
            >
              <input
                class="challenge-checkbox mt-1 size-5 shrink-0 accent-green-500"
                type="checkbox"
                data-guardian-confirmation="true"
              />
              <span>Шүдээ угааж, асран хамгаалагчдаа харуулсан</span>
            </label>
            <label
              class="flex cursor-pointer items-start gap-4 rounded-2xl border-2 border-sky-100 p-4 font-semibold transition hover:border-sky-300 hover:bg-sky-50"
            >
              <input
                class="challenge-checkbox mt-1 size-5 shrink-0 accent-green-500"
                type="checkbox"
              />
              <span>Дэлгүүрээс амттан байнга авч идээгүй</span>
            </label>
          </fieldset>

          <p
            id="celebration-message"
            class="mt-6 hidden rounded-2xl bg-lime-100 p-5 text-center text-lg font-black text-green-800"
            role="status"
          >
            Баяр хүргэе, супер баатар аа! Өнөөдрийн бүх сорилтоо амжилттай биелүүллээ! 🎉
          </p>
          <div class="mt-5 text-center">
            <button
              id="reset-challenges"
              class="rounded-full border-2 border-sky-200 bg-white px-6 py-3 font-extrabold text-sky-700 transition hover:border-sky-400 hover:bg-sky-50 focus:outline-none focus:ring-4 focus:ring-sky-200"
              type="button"
            >
              Шинээр эхлэх
            </button>
          </div>
        </div>
      </section>

      <section
        id="зөвлөгөө"
        aria-labelledby="tips-title"
        class="mx-auto mt-10 max-w-6xl sm:mt-14"
      >
        <div class="mb-7 text-center">
          <span aria-hidden="true" class="text-4xl">💡</span>
          <h2
            id="tips-title"
            class="mt-2 text-3xl font-black text-sky-700 sm:text-4xl"
          >
            Супер Баатрын Нууц Зөвлөгөөнүүд
          </h2>
          <p class="mt-3 font-semibold text-slate-600">
            Эрүүл байхад туслах гурван супер нууцыг мэдэж аваарай!
          </p>
        </div>

        <div class="grid gap-5 md:grid-cols-3">
          <article
            class="relative overflow-hidden rounded-[1.75rem] border-4 border-yellow-300 bg-yellow-100 p-6 shadow-lg shadow-yellow-100 transition hover:-translate-y-1"
          >
            <span
              aria-hidden="true"
              class="absolute -right-2 -top-3 rotate-12 text-6xl opacity-30"
              >☕</span
            >
            <div class="relative">
              <span
                aria-hidden="true"
                class="inline-flex size-14 items-center justify-center rounded-2xl bg-yellow-300 text-3xl"
                >🍵</span
              >
              <h3 class="mt-4 text-xl font-black text-yellow-950">
                Бүлээн цайны дүрэм
              </h3>
              <p class="mt-3 leading-relaxed text-yellow-950">
                Буцлам халуун цай ам, хоолойг түлж, гэдсийг тавгүйтүүлж болно.
                Уухынхаа өмнө хөргөж бүлээсгээрэй — хүлээх нь ч бас супер хүч!
              </p>
            </div>
          </article>

          <article
            class="relative overflow-hidden rounded-[1.75rem] border-4 border-sky-300 bg-sky-100 p-6 shadow-lg shadow-sky-100 transition hover:-translate-y-1"
          >
            <span
              aria-hidden="true"
              class="absolute -right-2 -top-3 -rotate-12 text-6xl opacity-30"
              >🛡️</span
            >
            <div class="relative">
              <span
                aria-hidden="true"
                class="inline-flex size-14 items-center justify-center rounded-2xl bg-sky-300 text-3xl"
                >😷</span
              >
              <h3 class="mt-4 text-xl font-black text-sky-950">
                Цэвэр агаар ба Маск
              </h3>
              <p class="mt-3 leading-relaxed text-sky-950">
                Өвөл Улаанбаатарын агаар утаатай үед ам, хамраа сайн тагласан
                маск зүүгээрэй. Маск уушгийг чинь хамгаалах супер баатрын бамбай
                шиг тусална!
              </p>
            </div>
          </article>

          <article
            class="relative overflow-hidden rounded-[1.75rem] border-4 border-lime-300 bg-lime-100 p-6 shadow-lg shadow-lime-100 transition hover:-translate-y-1"
          >
            <span
              aria-hidden="true"
              class="absolute -right-2 -top-3 rotate-12 text-6xl opacity-30"
              >🌈</span
            >
            <div class="relative">
              <span
                aria-hidden="true"
                class="inline-flex size-14 items-center justify-center rounded-2xl bg-lime-300 text-3xl"
                >🥕</span
              >
              <h3 class="mt-4 text-xl font-black text-green-950">
                Солонгон хооллолт
              </h3>
              <p class="mt-3 leading-relaxed text-green-950">
                Өнгө өнгийн ногоо, жимс идэхэд биеийн хамгаалагч эсүүд чинь
                хүчтэй болоход тусална. Таваг дээрээ солонгын өнгө нэмээрэй!
              </p>
            </div>
          </article>
        </div>
      </section>

      <section
        id="унтах-зөвлөгөө"
        aria-labelledby="sleep-tips-title"
        class="mx-auto mt-10 max-w-6xl sm:mt-14"
      >
        <div class="mb-7 text-center">
          <span aria-hidden="true" class="text-4xl">🌙</span>
          <h2
            id="sleep-tips-title"
            class="mt-2 text-3xl font-black text-sky-700 sm:text-4xl"
          >
            Эрт унтах супер зөвлөгөө
          </h2>
        </div>
        <div class="grid gap-5 md:grid-cols-2">
          <section
            aria-labelledby="children-sleep-title"
            class="rounded-[1.75rem] border-4 border-violet-200 bg-violet-50 p-6 shadow-lg shadow-violet-100"
          >
            <span aria-hidden="true" class="text-4xl">🧒</span>
            <h3
              id="children-sleep-title"
              class="mt-3 text-xl font-black text-violet-950"
            >
              Хүүхдэд зориулсан зөвлөгөө
            </h3>
            <p class="mt-3 leading-relaxed text-violet-950">
              Орой бүр тогтсон цагтаа унтаж, унтахаасаа өмнө дэлгэцээ хол тавиарай.
              Шүдээ угааж, үлгэр сонсоод тайван амраарай!
            </p>
          </section>
          <section
            aria-labelledby="parents-sleep-title"
            class="rounded-[1.75rem] border-4 border-indigo-200 bg-indigo-50 p-6 shadow-lg shadow-indigo-100"
          >
            <span aria-hidden="true" class="text-4xl">👨‍👩‍👧</span>
            <h3
              id="parents-sleep-title"
              class="mt-3 text-xl font-black text-indigo-950"
            >
              Эцэг эхэд зориулсан зөвлөгөө
            </h3>
            <p class="mt-3 leading-relaxed text-indigo-950">
              Хүүхдийн насанд тохирсон тогтмол унтах цаг, тайван оройн дэглэм
              бий болгоход нь туслаарай. Унтахаас өмнө дэлгэцийн хэрэглээг
              багасгаж, өөрсдөө ч үлгэрлээрэй.
            </p>
          </section>
        </div>
      </section>

      <section
        id="видео"
        aria-labelledby="peer-tips-title"
        class="mx-auto mt-10 max-w-6xl sm:mt-14"
      >
        <div class="mb-7 text-center">
          <span aria-hidden="true" class="text-4xl">🎬</span>
          <h2
            id="peer-tips-title"
            class="mt-2 text-3xl font-black text-sky-700 sm:text-4xl"
          >
            Найзуудын Зөвлөгөө
          </h2>
          <p class="mt-3 font-semibold text-slate-600">
            Найзуудынхаа богино зөвлөгөөг сонирхоорой!
          </p>
        </div>

        <div class="grid grid-cols-2 gap-4 sm:grid-cols-4 sm:gap-5">
          <button
            class="video-preview group relative flex aspect-[9/16] items-end overflow-hidden rounded-3xl bg-gradient-to-br from-cyan-400 via-sky-500 to-blue-700 p-4 text-left shadow-lg shadow-sky-200 transition hover:-translate-y-1 focus:outline-none focus:ring-4 focus:ring-sky-300"
            type="button"
            aria-haspopup="dialog"
            aria-label="Видео үзэх: Ус уухын 3 ид шид"
          >
            <span aria-hidden="true" class="absolute inset-0 flex items-center justify-center text-8xl opacity-40">💧</span>
            <span
              aria-hidden="true"
              class="absolute left-1/2 top-1/2 flex size-14 -translate-x-1/2 -translate-y-1/2 items-center justify-center rounded-full bg-white/90 text-2xl text-sky-700 shadow-lg transition group-hover:scale-110"
              >▶</span
            >
            <span class="relative z-10 font-black leading-snug text-white drop-shadow-md">
              Ус уухын 3 ид шид
            </span>
          </button>

          <button
            class="video-preview group relative flex aspect-[9/16] items-end overflow-hidden rounded-3xl bg-gradient-to-br from-violet-400 via-fuchsia-500 to-pink-600 p-4 text-left shadow-lg shadow-fuchsia-200 transition hover:-translate-y-1 focus:outline-none focus:ring-4 focus:ring-fuchsia-300"
            type="button"
            aria-haspopup="dialog"
            aria-label="Видео үзэх: Нүдээ яаж амраах вэ?"
          >
            <span aria-hidden="true" class="absolute inset-0 flex items-center justify-center text-8xl opacity-40">👀</span>
            <span
              aria-hidden="true"
              class="absolute left-1/2 top-1/2 flex size-14 -translate-x-1/2 -translate-y-1/2 items-center justify-center rounded-full bg-white/90 text-2xl text-fuchsia-700 shadow-lg transition group-hover:scale-110"
              >▶</span
            >
            <span class="relative z-10 font-black leading-snug text-white drop-shadow-md">
              Нүдээ яаж амраах вэ?
            </span>
          </button>

          <button
            class="video-preview group relative flex aspect-[9/16] items-end overflow-hidden rounded-3xl bg-gradient-to-br from-orange-300 via-rose-400 to-red-500 p-4 text-left shadow-lg shadow-rose-200 transition hover:-translate-y-1 focus:outline-none focus:ring-4 focus:ring-rose-300"
            type="button"
            aria-haspopup="dialog"
            aria-label="Видео үзэх: Амттанаас татгалзах арга"
          >
            <span aria-hidden="true" class="absolute inset-0 flex items-center justify-center text-8xl opacity-40">🍭</span>
            <span
              aria-hidden="true"
              class="absolute left-1/2 top-1/2 flex size-14 -translate-x-1/2 -translate-y-1/2 items-center justify-center rounded-full bg-white/90 text-2xl text-rose-700 shadow-lg transition group-hover:scale-110"
              >▶</span
            >
            <span class="relative z-10 font-black leading-snug text-white drop-shadow-md">
              Амттанаас татгалзах арга
            </span>
          </button>

          <button
            class="video-preview group relative flex aspect-[9/16] items-end overflow-hidden rounded-3xl bg-gradient-to-br from-lime-300 via-green-400 to-emerald-600 p-4 text-left shadow-lg shadow-green-200 transition hover:-translate-y-1 focus:outline-none focus:ring-4 focus:ring-green-300"
            type="button"
            aria-haspopup="dialog"
            aria-label="Видео үзэх: Хөдөлгөөний супер нууц"
          >
            <span aria-hidden="true" class="absolute inset-0 flex items-center justify-center text-8xl opacity-40">🏃</span>
            <span
              aria-hidden="true"
              class="absolute left-1/2 top-1/2 flex size-14 -translate-x-1/2 -translate-y-1/2 items-center justify-center rounded-full bg-white/90 text-2xl text-green-700 shadow-lg transition group-hover:scale-110"
              >▶</span
            >
            <span class="relative z-10 font-black leading-snug text-white drop-shadow-md">
              Хөдөлгөөний супер нууц
            </span>
          </button>
        </div>
      </section>
    </main>
    <footer class="mt-12 bg-sky-700 px-5 py-8 text-center text-white sm:px-8">
      <p class="font-black">🦸 Супер Баатар</p>
      <p class="mt-2 text-sm font-semibold text-sky-100">
        Эрүүл мэндээ хайрлаж, өдөр бүр инээмсэглээрэй!
      </p>
    </footer>
    <dialog
      id="video-modal"
      aria-labelledby="video-modal-title"
      class="w-[calc(100%-2rem)] max-w-md rounded-3xl border-0 bg-white p-0 text-slate-800 shadow-2xl backdrop:bg-slate-950/60"
    >
      <div class="relative p-8 text-center">
        <button
          id="close-video-modal"
          class="absolute right-4 top-4 flex size-10 items-center justify-center rounded-full bg-sky-100 text-xl font-black text-sky-800 transition hover:bg-sky-200 focus:outline-none focus:ring-4 focus:ring-sky-300"
          type="button"
          aria-label="Хаах"
        >
          ×
        </button>
        <span aria-hidden="true" class="text-5xl">🎬</span>
        <h2
          id="video-modal-title"
          class="mt-4 text-2xl font-black text-sky-700"
        >
          Тун удахгүй!
        </h2>
        <p class="mt-3 text-lg font-bold text-slate-600">
          Видео удахгүй орно!
        </p>
      </div>
    </dialog>
    <dialog
      id="tooth-confirmation-modal"
      aria-labelledby="tooth-confirmation-title"
      class="w-[calc(100%-2rem)] max-w-md rounded-3xl border-0 bg-white p-0 text-slate-800 shadow-2xl backdrop:bg-slate-950/60"
    >
      <div class="p-8 text-center">
        <span aria-hidden="true" class="text-5xl">🪥</span>
        <h2
          id="tooth-confirmation-title"
          class="mt-4 text-2xl font-black text-sky-700"
        >
          Шүд угаасан баатрын баталгаа
        </h2>
        <p class="mt-3 font-semibold leading-relaxed text-slate-600">
          Шүдээ угааснаа асран хамгаалагчдаа харуулаад, хамтдаа баталгаажуулаарай.
        </p>
        <div class="mt-6 flex flex-wrap justify-center gap-3">
          <button
            id="cancel-tooth-confirmation"
            class="rounded-full bg-slate-100 px-5 py-3 font-extrabold text-slate-700 transition hover:bg-slate-200 focus:outline-none focus:ring-4 focus:ring-slate-200"
            type="button"
          >
            Буцах
          </button>
          <button
            id="confirm-tooth-brushing"
            class="rounded-full bg-lime-400 px-5 py-3 font-extrabold text-green-950 transition hover:bg-lime-300 focus:outline-none focus:ring-4 focus:ring-lime-200"
            type="button"
          >
            Баталгаажуулах
          </button>
        </div>
      </div>
    </dialog>
    <script>
      const challengeCheckboxes = document.querySelectorAll(".challenge-checkbox");
      const progressStorageKey = "superhero-daily-challenges";
      const previousChallengeCount = 5;
      const currentDate = getDateKey(new Date());
      const energyBar = document.getElementById("energy-bar");
      const energyProgress = document.getElementById("energy-progress");
      const energyValue = document.getElementById("energy-value");
      const scoreValue = document.getElementById("score-value");
      const totalXPValue = document.getElementById("total-xp");
      const streakValue = document.getElementById("streak-value");
      const heroLevel = document.getElementById("hero-level");
      const celebrationMessage = document.getElementById("celebration-message");
      const toothChallengeCheckbox = document.querySelector(
        '[data-guardian-confirmation="true"]',
      );
      const toothConfirmationModal = document.getElementById(
        "tooth-confirmation-modal",
      );
      const levelNames = [
        "Шинэ Баатар",
        "Эрч Хүчтэй Баатар",
        "Зоригт Баатар",
        "Мундаг Баатар",
        "Супер Баатар",
      ];
      let completedChallenges = Array(challengeCheckboxes.length).fill(false);
      let awardedChallenges = Array(challengeCheckboxes.length).fill(false);
      let totalXP = 0;
      let currentStreak = 0;
      let lastStreakDate = null;

      function getDateKey(date) {
        const year = date.getFullYear();
        const month = String(date.getMonth() + 1).padStart(2, "0");
        const day = String(date.getDate()).padStart(2, "0");
        return `${year}-${month}-${day}`;
      }

      function getYesterdayDateKey() {
        const yesterday = new Date();
        yesterday.setDate(yesterday.getDate() - 1);
        return getDateKey(yesterday);
      }

      function isBooleanArray(value, allowedLengths) {
        return (
          Array.isArray(value) &&
          allowedLengths.includes(value.length) &&
          value.every((item) => typeof item === "boolean")
        );
      }

      function loadChallengeProgress() {
        try {
          const storedValue = localStorage.getItem(progressStorageKey);
          if (storedValue === null) return;

          const savedProgress = JSON.parse(storedValue);
          let restoreCompletedChallenges = false;
          const allowedLengths = [
            previousChallengeCount,
            challengeCheckboxes.length,
          ];

          if (Array.isArray(savedProgress)) {
            if (!isBooleanArray(savedProgress, allowedLengths)) {
              throw new Error("Хадгалсан сорилтын мэдээллийн бүтэц буруу байна.");
            }
            completedChallenges = Array.from(
              { length: challengeCheckboxes.length },
              (_, index) => savedProgress[index] === true,
            );
            awardedChallenges = completedChallenges.slice();
            totalXP = awardedChallenges.filter(Boolean).length * 10;
            restoreCompletedChallenges = true;
          } else if (
            savedProgress &&
            savedProgress.version === 2 &&
            typeof savedProgress.date === "string" &&
            /^\d{4}-\d{2}-\d{2}$/.test(savedProgress.date) &&
            isBooleanArray(savedProgress.completedChallenges, [
              challengeCheckboxes.length,
            ]) &&
            isBooleanArray(savedProgress.awardedChallenges, [
              challengeCheckboxes.length,
            ]) &&
            Number.isSafeInteger(savedProgress.totalXP) &&
            savedProgress.totalXP >= 0 &&
            Number.isSafeInteger(savedProgress.currentStreak) &&
            savedProgress.currentStreak >= 0 &&
            (savedProgress.lastStreakDate === null ||
              (typeof savedProgress.lastStreakDate === "string" &&
                /^\d{4}-\d{2}-\d{2}$/.test(savedProgress.lastStreakDate)))
          ) {
            completedChallenges = savedProgress.completedChallenges;
            awardedChallenges = savedProgress.awardedChallenges;
            totalXP = savedProgress.totalXP;
            currentStreak = savedProgress.currentStreak;
            lastStreakDate = savedProgress.lastStreakDate;

            if (savedProgress.date !== currentDate) {
              completedChallenges = Array(challengeCheckboxes.length).fill(false);
              awardedChallenges = Array(challengeCheckboxes.length).fill(false);
            } else {
              restoreCompletedChallenges = true;
            }
          } else {
            throw new Error("Хадгалсан сорилтын мэдээллийн бүтэц буруу байна.");
          }

          challengeCheckboxes.forEach((checkbox, index) => {
            checkbox.checked =
              restoreCompletedChallenges && completedChallenges[index] === true;
          });
        } catch (error) {
          console.error("Өдөр тутмын сорилтын явцыг уншиж чадсангүй.", error);
        }
      }

      function saveChallengeProgress() {
        try {
          localStorage.setItem(
            progressStorageKey,
            JSON.stringify({
              version: 2,
              date: currentDate,
              completedChallenges: Array.from(
                challengeCheckboxes,
                (checkbox) => checkbox.checked,
              ),
              awardedChallenges,
              totalXP,
              currentStreak,
              lastStreakDate,
            }),
          );
        } catch (error) {
          console.error("Өдөр тутмын сорилтын явцыг хадгалж чадсангүй.", error);
        }
      }

   >   function awardXP(index) {
        if (awardedChallenges[index]) return;
        awardedChallenges[index] = true;
        totalXP += 10;
      }

      function updateChallenges() {
        const completedCount = document.querySelectorAll(
          ".challenge-checkbox:checked",
        ).length;
        const progress = Math.round(
          (completedCount / challengeCheckboxes.length) * 100,
        );
        const levelIndex = Math.min(
          Math.floor(progress / 20),
          levelNames.length - 1,
        );

        if (progress === 100 && lastStreakDate !== currentDate) {
          currentStreak =
            lastStreakDate === getYesterdayDateKey() ? currentStreak + 1 : 1;
          lastStreakDate = currentDate;
        }

        energyBar.style.width = `${progress}%`;
        energyProgress.setAttribute("aria-valuenow", progress);
        energyValue.textContent = `${progress}%`;
        scoreValue.textContent = `Өнөөдрийн XP: ${
          awardedChallenges.filter(Boolean).length * 10
        }`;
        totalXPValue.textContent = `${totalXP} XP`;
        const visibleStreak =
          lastStreakDate === currentDate ||
          lastStreakDate === getYesterdayDateKey()
            ? currentStreak
            : 0;
        streakValue.textContent = `${visibleStreak} өдөр`;
        heroLevel.textContent = `Түвшин ${levelIndex + 1}: ${levelNames[levelIndex]}`;
        celebrationMessage.classList.toggle("hidden", progress !== 100);
        saveChallengeProgress();
      }

      loadChallengeProgress();
      updateChallenges();
      Array.from(challengeCheckboxes).forEach((checkbox, index) => {
        checkbox.addEventListener("change", () => {
          if (checkbox.dataset.guardianConfirmation === "true" && checkbox.checked) {
            checkbox.checked = false;
            toothConfirmationModal.showModal();
            return;
          }
          if (checkbox.checked) awardXP(index);
          updateChallenges();
        });
      });
      document
        .getElementById("confirm-tooth-brushing")
        .addEventListener("click", () => {
          toothChallengeCheckbox.checked = true;
          awardXP(Array.from(challengeCheckboxes).indexOf(toothChallengeCheckbox));
          toothConfirmationModal.close();
          updateChallenges();
        });
      document
        .getElementById("cancel-tooth-confirmation")
        .addEventListener("click", () => toothConfirmationModal.close());
      document
        .getElementById("reset-challenges")
        .addEventListener("click", () => {
          challengeCheckboxes.forEach((checkbox) => {
            checkbox.checked = false;
          });
          updateChallenges();
        });

      const videoModal = document.getElementById("video-modal");
      document.querySelectorAll(".video-preview").forEach((button) => {
        button.addEventListener("click", () => videoModal.showModal());
      });
      document
        .getElementById("close-video-modal")
        .addEventListener("click", () => videoModal.close());
      videoModal.addEventListener("click", (event) => {
        if (event.target === videoModal) videoModal.close();
      });
      document.addEventListener("keydown", (event) => {
        if (event.key === "Escape") {
          if (videoModal.open) videoModal.close();
          if (toothConfirmationModal.open) toothConfirmationModal.close();
        }
      });
    </script>
  </body>
</html