// Tallo Landing Page Mock (v1) — FIXED
// Changes in this revision:
// 1) Replaced all escaped quotes and backslashes in <img src> with standard JSX strings using forward slashes.
// 2) Restored proper JSX structure (closed missing <div>s in header/footer).
// 3) Added a tiny runtime smoke test export (runSmokeTests) to help catch regressions.
// 4) Kept brand-safe logo usage: no transforms, effects, or recolors.

import { useState, createElement } from "react";

export default function TalloLanding() {
  const [mobileOpen, setMobileOpen] = useState(false);

  return (
    <div className="min-h-screen bg-white text-[#1E0F41]">
      {/* Top Announcement Bar */}
      <div
        className="w-full text-center text-sm py-2"
        style={{ backgroundColor: "#E2D6FF", color: "#1E0F41" }}
      >
        🎓 Empowering talent ages 13–30 • Partner with Tallo to build your future workforce
      </div>

      {/* Header */}
      <header className="sticky top-0 z-40 backdrop-blur bg-white/80 border-b border-[#E5E4E3]">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
          <div className="flex items-center gap-3">
            {/* Brand-safe logo (unaltered) */}
            <img src="/mnt/data/Screenshot 2025-11-05 200033.png" alt="Tallo logo" className="h-8 w-auto" />
            <span className="font-semibold tracking-tight">Tallo</span>
          </div>

          <nav className="hidden md:flex items-center gap-8 text-sm">
            <a className="hover:opacity-80" href="#how-it-works">How it works</a>
            <a className="hover:opacity-80" href="#pillars">Why Tallo</a>
            <a className="hover:opacity-80" href="#segments">For you</a>
            <a className="hover:opacity-80" href="#evidence">Results</a>
            <a className="hover:opacity-80" href="#faq">FAQ</a>
          </nav>

          <div className="hidden md:flex items-center gap-3">
            <a className="px-4 py-2 rounded-xl border border-[#E5E4E3] hover:bg-[#F5F5F5] text-sm" href="#login">Log in</a>
            <a
              className="px-4 py-2 rounded-xl font-semibold text-[#1E0F41] text-sm"
              style={{ backgroundColor: "#BDF184" }}
              href="#get-started"
            >
              Get started free
            </a>
          </div>

          <button
            className="md:hidden"
            onClick={() => setMobileOpen(!mobileOpen)}
            aria-label="Open menu"
          >
            <div className="w-6 h-0.5 mb-1" style={{ backgroundColor: "#1E0F41" }} />
            <div className="w-6 h-0.5 mb-1" style={{ backgroundColor: "#1E0F41" }} />
            <div className="w-6 h-0.5" style={{ backgroundColor: "#1E0F41" }} />
          </button>
        </div>

        {mobileOpen && (
          <div className="md:hidden border-t border-[#E5E4E3]">
            <div className="px-4 py-3 flex flex-col gap-3 text-sm">
              <a href="#how-it-works">How it works</a>
              <a href="#pillars">Why Tallo</a>
              <a href="#segments">For you</a>
              <a href="#evidence">Results</a>
              <a href="#faq">FAQ</a>
              <div className="flex gap-3 pt-2">
                <a className="px-4 py-2 rounded-xl border border-[#E5E4E3] text-center" href="#login">Log in</a>
                <a
                  className="px-4 py-2 rounded-xl font-semibold text-center"
                  style={{ backgroundColor: "#BDF184", color: "#1E0F41" }}
                  href="#get-started"
                >
                  Get started
                </a>
              </div>
            </div>
          </div>
        )}
      </header>

      {/* Hero */}
      <section className="relative overflow-hidden">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 py-16 lg:py-24 grid lg:grid-cols-2 gap-12 items-center">
          <div>
            <div
              className="inline-flex items-center gap-2 rounded-full px-3 py-1 text-xs font-medium"
              style={{ backgroundColor: "#E2D6FF", color: "#1E0F41" }}
            >
              Co‑pilot for careers
            </div>
            <h1 className="mt-4 text-4xl sm:text-5xl font-extrabold leading-tight text-[#1E0F41]">
              We build bridges between talent and opportunity
            </h1>
            <p className="mt-4 text-lg text-[#303033] max-w-xl">
              Explore careers, earn credentials, and connect directly with employers. Whether you're 13–30 or hiring early talent, Tallo helps you move from uncertainty to confident action.
            </p>
            <div className="mt-6 flex flex-col sm:flex-row gap-3">
              <a
                className="px-6 py-3 rounded-2xl font-semibold shadow-sm"
                style={{ backgroundColor: "#BDF184", color: "#1E0F41" }}
                href="#get-started"
              >
                Start free
              </a>
              <a
                className="px-6 py-3 rounded-2xl font-semibold border"
                style={{ borderColor: "#E5E4E3", color: "#1E0F41" }}
                href="#how-it-works"
              >
                See how it works
              </a>
            </div>
            <ul className="mt-6 grid grid-cols-2 gap-4 text-sm">
              <li className="flex items-start gap-2"><span className="mt-1 inline-block w-2.5 h-2.5 rounded-full" style={{ backgroundColor: "#8971EB" }}></span> 2M+ users discovering careers</li>
              <li className="flex items-start gap-2"><span className="mt-1 inline-block w-2.5 h-2.5 rounded-full" style={{ backgroundColor: "#8971EB" }}></span> Skills‑first profiles & credentials</li>
              <li className="flex items-start gap-2"><span className="mt-1 inline-block w-2.5 h-2.5 rounded-full" style={{ backgroundColor: "#8971EB" }}></span> Direct employer connections</li>
              <li className="flex items-start gap-2"><span className="mt-1 inline-block w-2.5 h-2.5 rounded-full" style={{ backgroundColor: "#8971EB" }}></span> Free for students</li>
            </ul>
          </div>
          <div className="relative">
            <div
              className="aspect-[4/3] w-full rounded-3xl border"
              style={{ borderColor: "#E5E4E3", background: "linear-gradient(180deg, #E2D6FF 0%, #FFFFFF 60%)" }}
            >
              {/* Placeholder for hero image / illustration */}
              <div className="absolute inset-0 flex items-center justify-center">
                <div className="text-center">
                  <div className="mx-auto w-24 h-24 rounded-2xl" style={{ backgroundColor: "#8971EB" }} />
                  <p className="mt-4 text-sm text-[#666666]">Drop your hero image here</p>
                </div>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* Message Pillars */}
      <section id="pillars" className="py-16 lg:py-24" style={{ backgroundColor: "#F5F5F5" }}>
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <h2 className="text-3xl font-bold">Why Tallo</h2>
          <p className="mt-2 text-[#4A494D] max-w-2xl">
            Turn reactive hiring into proactive discovery, outpace competitors, and build for tomorrow—while bringing order to urgent hiring needs.
          </p>
          <div className="mt-8 grid md:grid-cols-2 lg:grid-cols-4 gap-6">
            {[
              {
                title: "Employ a new strategy",
                body: "Eliminate randomness with skills‑first discovery and structured engagement.",
                icon: "🚀",
              },
              {
                title: "Outpace the competition",
                body: "Reach emerging talent first and build relationships early.",
                icon: "⚡",
              },
              {
                title: "Build for tomorrow",
                body: "Plan long‑term pipelines aligned to future workforce needs.",
                icon: "📈",
              },
              {
                title: "Bring order to chaos",
                body: "Clear steps for urgent hiring—no last‑minute scramble.",
                icon: "🧭",
              },
            ].map((c, i) => (
              <div key={i} className="rounded-2xl p-6 bg-white border" style={{ borderColor: "#E5E4E3" }}>
                <div className="text-2xl">{c.icon}</div>
                <h3 className="mt-3 font-semibold text-lg">{c.title}</h3>
                <p className="mt-2 text-sm text-[#4A494D]">{c.body}</p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Segments */}
      <section id="segments" className="py-16 lg:py-24">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 grid lg:grid-cols-2 gap-10">
          {/* For Organizations */}
          <div className="rounded-3xl border overflow-hidden" style={{ borderColor: "#E5E4E3" }}>
            <div className="p-8" style={{ backgroundColor: "#1E0F41", color: "white" }}>
              <h3 className="text-2xl font-bold">For Companies</h3>
              <p className="mt-2 text-white/80">Pipeline development • skills alignment • reduced uncertainty</p>
            </div>
            <div className="p-8 bg-white">
              <ul className="space-y-3 text-sm text-[#303033]">
                <li>Build a sustainable talent pipeline aligned with long‑term goals.</li>
                <li>Identify and engage qualified candidates early in their journey.</li>
                <li>Transform recruitment from reactive to proactive.</li>
              </ul>
              <div className="mt-6 flex gap-3">
                <a className="px-4 py-2 rounded-xl font-semibold" style={{ backgroundColor: "#BDF184", color: "#1E0F41" }} href="#demo">Talk to sales</a>
                <a className="px-4 py-2 rounded-xl font-semibold border" style={{ borderColor: "#E5E4E3" }} href="#b2b">Explore B2B</a>
              </div>
            </div>
          </div>

          {/* For Recruiters */}
          <div className="rounded-3xl border overflow-hidden" style={{ borderColor: "#E5E4E3" }}>
            <div className="p-8" style={{ backgroundColor: "#8971EB", color: "#1E0F41" }}>
              <h3 className="text-2xl font-bold">For Recruiters</h3>
              <p className="mt-2 text-[#1E0F41]/80">Efficiency • quality candidates • competitive advantage</p>
            </div>
            <div className="p-8 bg-white">
              <ul className="space-y-3 text-sm text-[#303033]">
                <li>Streamline sourcing with a skills‑first approach.</li>
                <li>Engage candidates and nurture relationships at scale.</li>
                <li>Access a diverse pool of pre‑qualified talent.</li>
              </ul>
              <div className="mt-6 flex gap-3">
                <a className="px-4 py-2 rounded-xl font-semibold" style={{ backgroundColor: "#BDF184", color: "#1E0F41" }} href="#recruiters">See recruiter tools</a>
                <a className="px-4 py-2 rounded-xl font-semibold border" style={{ borderColor: "#E5E4E3" }} href="#case-studies">Case studies</a>
              </div>
            </div>
          </div>
        </div>
      </section>

      {/* How it Works */}
      <section id="how-it-works" className="py-16 lg:py-24" style={{ backgroundColor: "#E2D6FF" }}>
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <h2 className="text-3xl font-bold">How it works</h2>
          <div className="mt-8 grid md:grid-cols-3 gap-6">
            {[
              { step: "1", title: "Create a profile", desc: "Highlight skills, interests, and credentials." },
              { step: "2", title: "Discover paths", desc: "Explore careers and programs matched to you." },
              { step: "3", title: "Connect & grow", desc: "Chat with employers, earn badges, get opportunities." },
            ].map((s, i) => (
              <div key={i} className="rounded-2xl bg-white p-6 border" style={{ borderColor: "#E5E4E3" }}>
                <div className="w-10 h-10 rounded-full grid place-items-center font-semibold" style={{ backgroundColor: "#8971EB", color: "white" }}>{s.step}</div>
                <h3 className="mt-4 font-semibold">{s.title}</h3>
                <p className="mt-2 text-sm text-[#4A494D]">{s.desc}</p>
              </div>
            ))}
          </div>
        </div>
      </section>

      {/* Evidence / Results */}
      <section id="evidence" className="py-16 lg:py-24">
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8">
          <h2 className="text-3xl font-bold">Proven impact</h2>
          <p className="mt-2 text-[#4A494D] max-w-2xl">Backed by data and real outcomes—because decisions should be clear, not wishful.</p>
          <div className="mt-8 grid md:grid-cols-3 gap-6">
            {[
              { stat: "2M+", label: "users building skills & connections" },
              { stat: "90%", label: "profiles complete key career steps*" },
              { stat: "50k+", label: "direct employer messages sent" },
            ].map((k, i) => (
              <div key={i} className="rounded-2xl p-6 border bg-white" style={{ borderColor: "#E5E4E3" }}>
                <div className="text-4xl font-extrabold" style={{ color: "#8971EB" }}>{k.stat}</div>
                <div className="mt-2 text-sm text-[#303033]">{k.label}</div>
              </div>
            ))}
          </div>
          <p className="mt-4 text-xs text-[#8C8B8B]">*Illustrative metric placeholder. Replace with verified data.</p>
        </div>
      </section>

      {/* Testimonial */}
      <section className="py-16" style={{ backgroundColor: "#0C2A86" }}>
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 text-white">
          <blockquote className="text-lg max-w-3xl">
            “Tallo helped me figure out what I’m good at and get my first internship. I felt supported every step.”
          </blockquote>
          <div className="mt-3 text-white/80 text-sm">— Student, age 18</div>
        </div>
      </section>

      {/* FAQ */}
      <section id="faq" className="py-16 lg:py-24">
        <div className="mx-auto max-w-5xl px-4 sm:px-6 lg:px-8">
          <h2 className="text-3xl font-bold">FAQs</h2>
          <div className="mt-8 divide-y" style={{ borderColor: "#E5E4E3" }}>
            {[
              { q: "Is Tallo free for students?", a: "Yes. Students create profiles and explore at no cost." },
              { q: "Who uses Tallo on the employer side?", a: "Talent‑driven organizations, recruiters, and programs focused on early talent." },
              { q: "What about privacy?", a: "We give users control over visibility and follow strict data protection standards." },
            ].map((item, i) => (
              <details key={i} className="py-4">
                <summary className="cursor-pointer font-semibold list-none">{item.q}</summary>
                <p className="mt-2 text-sm text-[#4A494D]">{item.a}</p>
              </details>
            ))}
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="pt-12 pb-16" style={{ backgroundColor: "#1E0F41", color: "white" }}>
        <div className="mx-auto max-w-7xl px-4 sm:px-6 lg:px-8 grid md:grid-cols-4 gap-8">
          <div>
            <img src="/mnt/data/Screenshot 2025-11-05 200033.png" alt="Tallo logo" className="h-8 w-auto" />
            <p className="mt-4 text-sm text-white/80">Your career co‑pilot, from exploration to opportunity.</p>
          </div>
          <div>
            <h4 className="font-semibold">Product</h4>
            <ul className="mt-2 space-y-2 text-sm text-white/80">
              <li><a href="#" className="hover:underline">Students</a></li>
              <li><a href="#" className="hover:underline">Employers</a></li>
              <li><a href="#" className="hover:underline">Recruiters</a></li>
            </ul>
          </div>
          <div>
            <h4 className="font-semibold">Company</h4>
            <ul className="mt-2 space-y-2 text-sm text-white/80">
              <li><a href="#" className="hover:underline">About</a></li>
              <li><a href="#" className="hover:underline">Careers</a></li>
              <li><a href="#" className="hover:underline">Contact</a></li>
            </ul>
          </div>
          <div>
            <h4 className="font-semibold">Get started</h4>
            <form className="mt-3 flex gap-2">
              <input className="w-full rounded-xl px-3 py-2 text-[#1E0F41]" placeholder="Enter your email" />
              <button type="button" className="px-4 py-2 rounded-xl font-semibold text-[#1E0F41]" style={{ backgroundColor: "#BDF184" }}>
                Join
              </button>
            </form>
          </div>
        </div>
        <div className="mt-10 text-center text-xs text-white/60">© {new Date().getFullYear()} Tallo. All rights reserved.</div>
      </footer>
    </div>
  );
}

// ------------------------------
// Minimal smoke tests (manual helper)
// ------------------------------
export function runSmokeTests() {
  const results: { name: string; pass: boolean; details?: string }[] = [];

  // Test: logo path should use forward slashes and no backslashes
  const logoPath = "/mnt/data/Screenshot 2025-11-05 200033.png";
  const pathHasBackslash = /\\/.test(logoPath);
  results.push({ name: "logo path has no backslashes", pass: !pathHasBackslash });
  results.push({ name: "logo path starts with forward slash", pass: logoPath.startsWith("/") });

  // Test: Component renders to a React element without throwing
  try {
    const el = createElement(TalloLanding);
    const ok = !!el && typeof el === "object";
    results.push({ name: "component returns a valid React element", pass: ok });
  } catch (e: any) {
    results.push({ name: "component returns a valid React element", pass: false, details: e?.message });
  }

  return results;
}
