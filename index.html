import { useState, useEffect, useRef } from "react";

/* ─── Palette & tokens ─────────────────────────────────────────── */
const C = {
  blue:    "#2563EB",
  blueL:   "#EFF6FF",
  blueMid: "#DBEAFE",
  blueDk:  "#1D4ED8",
  teal:    "#0D9488",
  slate:   "#0F172A",
  slateM:  "#334155",
  muted:   "#64748B",
  border:  "#E2E8F0",
  bg:      "#F8FAFF",
  white:   "#FFFFFF",
};

/* ─── Tiny hook: intersection observer for scroll reveal ────────── */
function useVisible(threshold = 0.15) {
  const ref = useRef(null);
  const [vis, setVis] = useState(false);
  useEffect(() => {
    const obs = new IntersectionObserver(([e]) => { if (e.isIntersecting) { setVis(true); obs.disconnect(); } }, { threshold });
    if (ref.current) obs.observe(ref.current);
    return () => obs.disconnect();
  }, []);
  return [ref, vis];
}

/* ─── Fade-up wrapper ───────────────────────────────────────────── */
function FadeUp({ children, delay = 0, className = "" }) {
  const [ref, vis] = useVisible();
  return (
    <div ref={ref} className={className} style={{
      opacity: vis ? 1 : 0,
      transform: vis ? "translateY(0)" : "translateY(32px)",
      transition: `opacity 0.7s ease ${delay}s, transform 0.7s ease ${delay}s`,
    }}>{children}</div>
  );
}

/* ─── SVG Icons ─────────────────────────────────────────────────── */
const icons = {
  tooth: <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M12 2C9 2 6 4 6 7c0 2 .5 3.5 1 5.5C7.5 15 8 18 8 20c0 1.1.9 2 2 2h4c1.1 0 2-.9 2-2 0-2 .5-5 1-7.5.5-2 1-3.5 1-5.5 0-3-3-5-6-5z"/></svg>,
  check: <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><path d="M22 11.08V12a10 10 0 11-5.93-9.14"/><polyline points="22 4 12 14.01 9 11.01"/></svg>,
  star: <svg viewBox="0 0 24 24" fill="currentColor"><polygon points="12 2 15.09 8.26 22 9.27 17 14.14 18.18 21.02 12 17.77 5.82 21.02 7 14.14 2 9.27 8.91 8.26 12 2"/></svg>,
  calendar: <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><rect x="3" y="4" width="18" height="18" rx="2"/><line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/><line x1="3" y1="10" x2="21" y2="10"/></svg>,
  phone: <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07A19.5 19.5 0 013.07 9.8 19.79 19.79 0 01.22 1.18 2 2 0 012.22 0h3a2 2 0 012 1.72c.127.96.361 1.903.7 2.81a2 2 0 01-.45 2.11L6.91 7.91a16 16 0 006.16 6.16l1.27-1.27a2 2 0 012.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0122 16.92z"/></svg>,
  shield: <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>,
  sparkle: <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M12 3l1.5 5.5L19 10l-5.5 1.5L12 17l-1.5-5.5L5 10l5.5-1.5z"/></svg>,
  users: <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M17 21v-2a4 4 0 00-4-4H5a4 4 0 00-4 4v2"/><circle cx="9" cy="7" r="4"/><path d="M23 21v-2a4 4 0 00-3-3.87"/><path d="M16 3.13a4 4 0 010 7.75"/></svg>,
  zap: <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"/></svg>,
  heart: <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M20.84 4.61a5.5 5.5 0 00-7.78 0L12 5.67l-1.06-1.06a5.5 5.5 0 00-7.78 7.78l1.06 1.06L12 21.23l7.78-7.78 1.06-1.06a5.5 5.5 0 000-7.78z"/></svg>,
  clock: <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>,
  mapPin: <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0118 0z"/><circle cx="12" cy="10" r="3"/></svg>,
  mail: <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="1.8" strokeLinecap="round" strokeLinejoin="round"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>,
  chevronDown: <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><polyline points="6 9 12 15 18 9"/></svg>,
  arrow: <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round"><line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/></svg>,
};

/* ─── Data ──────────────────────────────────────────────────────── */
const SERVICES = [
  { icon: "🦷", name: "Teeth Cleaning", desc: "Professional scaling & polishing to remove plaque and keep gums healthy.", price: "₹800 – ₹1,500", color: "#EFF6FF" },
  { icon: "🔍", name: "Dental Checkup", desc: "Comprehensive oral examination with X-rays and personalised advice.", price: "₹500 – ₹1,000", color: "#F0FDF4" },
  { icon: "✨", name: "Teeth Whitening", desc: "In-office laser whitening for a noticeably brighter smile in one visit.", price: "₹5,000 – ₹8,000", color: "#FFFBEB" },
  { icon: "🩺", name: "Root Canal", desc: "Painless root canal therapy using rotary technology to save your tooth.", price: "₹4,000 – ₹9,000", color: "#FFF1F2" },
  { icon: "🔩", name: "Dental Implants", desc: "Titanium implants for natural-looking, lifetime-lasting tooth replacement.", price: "₹25,000+", color: "#F5F3FF" },
  { icon: "😁", name: "Braces & Aligners", desc: "Metal braces or clear Invisalign-style aligners for a perfectly straight smile.", price: "₹30,000+", color: "#ECFDF5" },
];

const DOCTORS = [
  { initials: "DR", name: "Dr. Rahul Mehta", spec: "Prosthodontist & Implantologist", exp: "12 Years", rating: "4.9", bg: "#DBEAFE" },
  { initials: "DS", name: "Dr. Sneha Patel", spec: "Orthodontist & Aligner Specialist", exp: "9 Years", rating: "4.8", bg: "#D1FAE5" },
  { initials: "DK", name: "Dr. Karan Iyer", spec: "Endodontist & Oral Surgeon", exp: "14 Years", rating: "5.0", bg: "#FDE8FF" },
];

const TESTIMONIALS = [
  { name: "Priya Sharma", location: "Mumbai", text: "I was terrified of dentists but the team here completely changed my experience. Painless root canal, quick recovery, and the staff explained every step.", rating: 5, initials: "PS", treatment: "Root Canal" },
  { name: "Amit Verma", location: "Pune", text: "Best dental clinic I've visited in years. Dr. Mehta is incredibly skilled and calming. My implant looks completely natural — couldn't be happier.", rating: 5, initials: "AV", treatment: "Dental Implants" },
  { name: "Kavya Nair", location: "Bangalore", text: "Got Invisalign here and the transformation is unbelievable! Dr. Sneha was thorough throughout the process. Highly recommend for aligners.", rating: 5, initials: "KN", treatment: "Clear Aligners" },
];

const FAQS = [
  { q: "Do you accept walk-ins?", a: "Yes, we welcome walk-ins based on availability. However, we strongly recommend booking an appointment to guarantee your preferred time slot and avoid waiting." },
  { q: "Is the first consultation free?", a: "Yes! Your initial consultation including a basic oral examination is completely complimentary. X-rays or specific diagnostics may be charged separately if required." },
  { q: "Can I reschedule my appointment?", a: "Absolutely. You can reschedule up to 24 hours before your appointment via WhatsApp, phone call, or by filling our online form — no cancellation fees." },
  { q: "Do you accept insurance?", a: "We work with most major dental insurance providers. Please carry your insurance card and policy details; our team will help verify your coverage before treatment." },
];

/* ─── Pill / chip ───────────────────────────────────────────────── */
function Chip({ children, color = C.blue }) {
  return (
    <span style={{ display: "inline-flex", alignItems: "center", gap: 6, fontSize: 12, fontWeight: 600, color, background: color + "15", border: `1px solid ${color}30`, borderRadius: 100, padding: "4px 12px", letterSpacing: "0.04em" }}>
      {children}
    </span>
  );
}

/* ─── NAVBAR ────────────────────────────────────────────────────── */
function Navbar() {
  const [scroll, setScroll] = useState(false);
  useEffect(() => { const fn = () => setScroll(window.scrollY > 20); window.addEventListener("scroll", fn); return () => window.removeEventListener("scroll", fn); }, []);
  return (
    <nav style={{
      position: "fixed", top: 0, left: 0, right: 0, zIndex: 100,
      background: scroll ? "rgba(255,255,255,0.92)" : "transparent",
      backdropFilter: scroll ? "blur(20px)" : "none",
      borderBottom: scroll ? `1px solid ${C.border}` : "none",
      transition: "all 0.4s ease",
      padding: "0 40px",
    }}>
      <div style={{ maxWidth: 1200, margin: "0 auto", height: 68, display: "flex", alignItems: "center", justifyContent: "space-between" }}>
        <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
          <div style={{ width: 36, height: 36, borderRadius: 10, background: `linear-gradient(135deg, ${C.blue}, ${C.teal})`, display: "flex", alignItems: "center", justifyContent: "center" }}>
            <span style={{ color: "#fff", fontSize: 18 }}>🦷</span>
          </div>
          <div>
            <div style={{ fontFamily: "'Playfair Display', Georgia, serif", fontSize: 17, fontWeight: 700, color: C.slate, letterSpacing: "-0.02em" }}>SmileFirst</div>
            <div style={{ fontSize: 10, color: C.muted, fontWeight: 500, letterSpacing: "0.08em", marginTop: -2 }}>DENTAL CLINIC</div>
          </div>
        </div>
        <div style={{ display: "flex", gap: 8, alignItems: "center" }}>
          <a href="tel:+919876543210" style={{ display: "flex", alignItems: "center", gap: 6, fontSize: 13, fontWeight: 500, color: C.slateM, textDecoration: "none", padding: "8px 14px", borderRadius: 10, border: `1px solid ${C.border}`, background: "#fff" }}>
            <span style={{ width: 15, height: 15 }}>{icons.phone}</span> +91 98765 43210
          </a>
          <a href="#book" style={{ display: "flex", alignItems: "center", gap: 6, fontSize: 13, fontWeight: 600, color: "#fff", textDecoration: "none", padding: "8px 18px", borderRadius: 10, background: `linear-gradient(135deg, ${C.blue}, ${C.blueDk})`, boxShadow: `0 4px 14px ${C.blue}40` }}>
            Book Now
          </a>
        </div>
      </div>
    </nav>
  );
}

/* ─── HERO ──────────────────────────────────────────────────────── */
function Hero() {
  return (
    <section style={{ minHeight: "100vh", background: `linear-gradient(160deg, #F0F7FF 0%, #FFFFFF 50%, #F0FFF9 100%)`, paddingTop: 100, position: "relative", overflow: "hidden" }}>
      {/* Background orbs */}
      <div style={{ position: "absolute", width: 600, height: 600, borderRadius: "50%", background: `radial-gradient(circle, ${C.blue}0A 0%, transparent 70%)`, top: -100, right: -100, pointerEvents: "none" }} />
      <div style={{ position: "absolute", width: 400, height: 400, borderRadius: "50%", background: `radial-gradient(circle, ${C.teal}08 0%, transparent 70%)`, bottom: 0, left: -100, pointerEvents: "none" }} />

      <div style={{ maxWidth: 1200, margin: "0 auto", padding: "60px 40px 80px", display: "grid", gridTemplateColumns: "1fr 1fr", gap: 60, alignItems: "center" }}>
        {/* Left */}
        <div style={{ animation: "fadeUp 0.8s ease both" }}>
          <Chip color={C.teal}>🏆 #1 Rated Clinic in the City</Chip>
          <h1 style={{ fontFamily: "'Playfair Display', Georgia, serif", fontSize: "clamp(38px, 4.5vw, 58px)", fontWeight: 800, color: C.slate, lineHeight: 1.1, marginTop: 20, marginBottom: 20, letterSpacing: "-0.03em" }}>
            Book Your Dental<br />
            <span style={{ background: `linear-gradient(135deg, ${C.blue}, ${C.teal})`, WebkitBackgroundClip: "text", WebkitTextFillColor: "transparent" }}>Appointment</span>
            <br />in Minutes
          </h1>
          <p style={{ fontSize: 17, color: C.muted, lineHeight: 1.75, maxWidth: 440, marginBottom: 36, fontWeight: 400 }}>
            Experienced dentists, modern equipment, and comfortable care for your entire family — all in one place.
          </p>

          {/* Trust badges */}
          <div style={{ display: "flex", gap: 12, flexWrap: "wrap", marginBottom: 36 }}>
            {["✓ 5000+ Happy Patients", "✓ 4.9★ Rating", "✓ Same-Day Appointments"].map(t => (
              <span key={t} style={{ fontSize: 13, fontWeight: 600, color: C.blue, background: C.blueL, border: `1px solid ${C.blueMid}`, borderRadius: 100, padding: "6px 14px" }}>{t}</span>
            ))}
          </div>

          <div style={{ display: "flex", gap: 12, flexWrap: "wrap" }}>
            <a href="#book" style={{ display: "inline-flex", alignItems: "center", gap: 8, background: `linear-gradient(135deg, ${C.blue}, ${C.blueDk})`, color: "#fff", fontSize: 15, fontWeight: 600, padding: "14px 28px", borderRadius: 14, textDecoration: "none", boxShadow: `0 8px 24px ${C.blue}40`, transition: "transform 0.2s, box-shadow 0.2s" }}
              onMouseEnter={e => { e.currentTarget.style.transform = "translateY(-2px)"; e.currentTarget.style.boxShadow = `0 12px 32px ${C.blue}55`; }}
              onMouseLeave={e => { e.currentTarget.style.transform = ""; e.currentTarget.style.boxShadow = `0 8px 24px ${C.blue}40`; }}>
              {icons.calendar} Book Appointment
            </a>
            <a href="tel:+919876543210" style={{ display: "inline-flex", alignItems: "center", gap: 8, background: "#fff", color: C.slate, fontSize: 15, fontWeight: 600, padding: "14px 28px", borderRadius: 14, textDecoration: "none", border: `1.5px solid ${C.border}`, boxShadow: "0 4px 16px rgba(0,0,0,0.06)" }}>
              {icons.phone} Call Now
            </a>
          </div>
        </div>

        {/* Right — visual dentist card */}
        <div style={{ position: "relative", animation: "fadeUp 0.8s ease 0.15s both" }}>
          <div style={{ borderRadius: 24, background: `linear-gradient(145deg, ${C.blueMid} 0%, #B7F1E8 100%)`, height: 480, display: "flex", alignItems: "center", justifyContent: "center", position: "relative", overflow: "hidden", boxShadow: "0 32px 80px rgba(37,99,235,0.18)" }}>
            <div style={{ fontSize: 120, animation: "float 4s ease-in-out infinite" }}>🦷</div>
            {/* Floating stats */}
            <div style={{ position: "absolute", top: 28, left: 28, background: "rgba(255,255,255,0.92)", backdropFilter: "blur(12px)", borderRadius: 14, padding: "12px 18px", boxShadow: "0 8px 24px rgba(0,0,0,0.08)" }}>
              <div style={{ fontSize: 22, fontWeight: 800, color: C.slate, fontFamily: "'Playfair Display', Georgia, serif" }}>5,000+</div>
              <div style={{ fontSize: 12, color: C.muted, fontWeight: 500 }}>Happy Patients</div>
            </div>
            <div style={{ position: "absolute", bottom: 28, right: 28, background: "rgba(255,255,255,0.92)", backdropFilter: "blur(12px)", borderRadius: 14, padding: "12px 18px", boxShadow: "0 8px 24px rgba(0,0,0,0.08)", display: "flex", alignItems: "center", gap: 8 }}>
              <span style={{ fontSize: 24 }}>⭐</span>
              <div><div style={{ fontSize: 20, fontWeight: 800, color: C.slate, fontFamily: "'Playfair Display', Georgia, serif" }}>4.9</div><div style={{ fontSize: 11, color: C.muted }}>Google Rating</div></div>
            </div>
            <div style={{ position: "absolute", bottom: 28, left: 28, background: "rgba(255,255,255,0.92)", backdropFilter: "blur(12px)", borderRadius: 14, padding: "10px 14px", boxShadow: "0 8px 24px rgba(0,0,0,0.08)" }}>
              <div style={{ display: "flex", alignItems: "center", gap: 6 }}>
                <div style={{ width: 8, height: 8, borderRadius: "50%", background: "#10B981", boxShadow: "0 0 0 3px #10B98130", animation: "blink 2s infinite" }} />
                <span style={{ fontSize: 12, fontWeight: 600, color: C.slate }}>Open Today</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>
  );
}

/* ─── BOOKING FORM ──────────────────────────────────────────────── */
function BookingForm() {
  const [form, setForm] = useState({ name: "", phone: "", email: "", service: "", date: "", time: "", notes: "" });
  const [errors, setErrors] = useState({});
  const [submitted, setSubmitted] = useState(false);
  const [loading, setLoading] = useState(false);
  const set = (k, v) => setForm(f => ({ ...f, [k]: v }));

  const validate = () => {
    const e = {};
    if (!form.name.trim()) e.name = "Name is required";
    if (!/^\+?[\d\s-]{10,}$/.test(form.phone)) e.phone = "Enter a valid phone number";
    if (!/\S+@\S+\.\S+/.test(form.email)) e.email = "Enter a valid email";
    if (!form.service) e.service = "Please select a service";
    if (!form.date) e.date = "Select a date";
    if (!form.time) e.time = "Select a time";
    return e;
  };

  const submit = () => {
    const e = validate();
    if (Object.keys(e).length) { setErrors(e); return; }
    setErrors({}); setLoading(true);
    setTimeout(() => { setLoading(false); setSubmitted(true); }, 1800);
  };

  const fieldStyle = (k) => ({
    width: "100%", padding: "13px 16px", fontSize: 14, fontFamily: "inherit",
    borderRadius: 12, border: `1.5px solid ${errors[k] ? "#EF4444" : C.border}`,
    outline: "none", background: "#fff", color: C.slate, transition: "border 0.2s, box-shadow 0.2s",
    boxSizing: "border-box",
  });

  return (
    <section id="book" style={{ background: `linear-gradient(160deg, #0F172A 0%, #1E3A8A 100%)`, padding: "80px 40px", position: "relative", overflow: "hidden" }}>
      <div style={{ position: "absolute", inset: 0, backgroundImage: "radial-gradient(ellipse 60% 50% at 80% 50%, rgba(37,99,235,0.2) 0%, transparent 70%)", pointerEvents: "none" }} />
      <div style={{ maxWidth: 900, margin: "0 auto", position: "relative" }}>
        <FadeUp>
          <div style={{ textAlign: "center", marginBottom: 44 }}>
            <Chip color="#60A5FA">📅 Schedule Online</Chip>
            <h2 style={{ fontFamily: "'Playfair Display', Georgia, serif", fontSize: "clamp(30px, 4vw, 46px)", fontWeight: 800, color: "#fff", marginTop: 16, marginBottom: 12, letterSpacing: "-0.02em" }}>Book Your Appointment</h2>
            <p style={{ fontSize: 16, color: "rgba(255,255,255,0.55)", fontWeight: 400 }}>We'll confirm within 2 hours. Free consultation on your first visit.</p>
          </div>
        </FadeUp>

        <FadeUp delay={0.1}>
          <div style={{ background: "rgba(255,255,255,0.97)", borderRadius: 24, padding: "44px 40px", boxShadow: "0 32px 80px rgba(0,0,0,0.25), 0 0 0 1px rgba(255,255,255,0.1)" }}>
            {submitted ? (
              <div style={{ textAlign: "center", padding: "40px 20px" }}>
                <div style={{ fontSize: 56, marginBottom: 20 }}>🎉</div>
                <h3 style={{ fontFamily: "'Playfair Display', Georgia, serif", fontSize: 28, fontWeight: 700, color: C.slate, marginBottom: 12 }}>Appointment Requested!</h3>
                <p style={{ color: C.muted, fontSize: 15, marginBottom: 28 }}>We've received your booking, {form.name.split(" ")[0]}. Our team will call you within 2 hours to confirm.</p>
                <a href="https://wa.me/919876543210" target="_blank" style={{ display: "inline-flex", alignItems: "center", gap: 8, background: "#25D366", color: "#fff", padding: "12px 24px", borderRadius: 12, textDecoration: "none", fontWeight: 600, fontSize: 14 }}>💬 Chat on WhatsApp</a>
              </div>
            ) : (
              <>
                <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16, marginBottom: 16 }}>
                  {[["Full Name", "name", "text", "e.g. Priya Sharma"], ["Phone Number", "phone", "tel", "+91 98765 43210"]].map(([label, key, type, ph]) => (
                    <div key={key}>
                      <label style={{ display: "block", fontSize: 12, fontWeight: 600, color: C.slateM, letterSpacing: "0.04em", textTransform: "uppercase", marginBottom: 6 }}>{label}</label>
                      <input type={type} placeholder={ph} value={form[key]} onChange={e => set(key, e.target.value)}
                        onFocus={e => e.target.style.borderColor = C.blue} onBlur={e => e.target.style.borderColor = errors[key] ? "#EF4444" : C.border}
                        style={fieldStyle(key)} />
                      {errors[key] && <div style={{ fontSize: 11, color: "#EF4444", marginTop: 4 }}>{errors[key]}</div>}
                    </div>
                  ))}
                </div>
                <div style={{ marginBottom: 16 }}>
                  <label style={{ display: "block", fontSize: 12, fontWeight: 600, color: C.slateM, letterSpacing: "0.04em", textTransform: "uppercase", marginBottom: 6 }}>Email Address</label>
                  <input type="email" placeholder="priya@example.com" value={form.email} onChange={e => set("email", e.target.value)}
                    onFocus={e => e.target.style.borderColor = C.blue} onBlur={e => e.target.style.borderColor = errors.email ? "#EF4444" : C.border}
                    style={fieldStyle("email")} />
                  {errors.email && <div style={{ fontSize: 11, color: "#EF4444", marginTop: 4 }}>{errors.email}</div>}
                </div>
                <div style={{ marginBottom: 16 }}>
                  <label style={{ display: "block", fontSize: 12, fontWeight: 600, color: C.slateM, letterSpacing: "0.04em", textTransform: "uppercase", marginBottom: 6 }}>Select Service</label>
                  <select value={form.service} onChange={e => set("service", e.target.value)}
                    onFocus={e => e.target.style.borderColor = C.blue} onBlur={e => e.target.style.borderColor = errors.service ? "#EF4444" : C.border}
                    style={{ ...fieldStyle("service"), appearance: "none", backgroundImage: `url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='7' fill='none'%3E%3Cpath d='M1 1l5 5 5-5' stroke='%2364748B' stroke-width='1.5' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E")`, backgroundRepeat: "no-repeat", backgroundPosition: "right 16px center", paddingRight: 40 }}>
                    <option value="">Choose a treatment…</option>
                    {SERVICES.map(s => <option key={s.name}>{s.name}</option>)}
                    <option>General Consultation</option>
                  </select>
                  {errors.service && <div style={{ fontSize: 11, color: "#EF4444", marginTop: 4 }}>{errors.service}</div>}
                </div>
                <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16, marginBottom: 16 }}>
                  {[["Preferred Date", "date", "date"], ["Preferred Time", "time", "time"]].map(([label, key, type]) => (
                    <div key={key}>
                      <label style={{ display: "block", fontSize: 12, fontWeight: 600, color: C.slateM, letterSpacing: "0.04em", textTransform: "uppercase", marginBottom: 6 }}>{label}</label>
                      <input type={type} value={form[key]} onChange={e => set(key, e.target.value)}
                        onFocus={e => e.target.style.borderColor = C.blue} onBlur={e => e.target.style.borderColor = errors[key] ? "#EF4444" : C.border}
                        style={fieldStyle(key)} />
                      {errors[key] && <div style={{ fontSize: 11, color: "#EF4444", marginTop: 4 }}>{errors[key]}</div>}
                    </div>
                  ))}
                </div>
                <div style={{ marginBottom: 24 }}>
                  <label style={{ display: "block", fontSize: 12, fontWeight: 600, color: C.slateM, letterSpacing: "0.04em", textTransform: "uppercase", marginBottom: 6 }}>Additional Notes</label>
                  <textarea placeholder="Any concerns, allergies, or special requests…" value={form.notes} onChange={e => set("notes", e.target.value)}
                    style={{ ...fieldStyle("notes"), minHeight: 80, resize: "vertical" }} />
                </div>
                <button onClick={submit} disabled={loading} style={{ width: "100%", padding: "15px", borderRadius: 14, background: loading ? "#93C5FD" : `linear-gradient(135deg, ${C.blue}, ${C.blueDk})`, color: "#fff", fontSize: 15, fontWeight: 700, border: "none", cursor: loading ? "not-allowed" : "pointer", boxShadow: `0 8px 24px ${C.blue}40`, transition: "all 0.3s", letterSpacing: "0.01em", display: "flex", alignItems: "center", justifyContent: "center", gap: 8 }}>
                  {loading ? (<><span style={{ display: "inline-block", width: 18, height: 18, border: "2px solid rgba(255,255,255,0.4)", borderTopColor: "#fff", borderRadius: "50%", animation: "spin 0.8s linear infinite" }} /> Confirming…</>) : (<>Confirm Appointment {icons.arrow}</>)}
                </button>
                <p style={{ textAlign: "center", fontSize: 12, color: C.muted, marginTop: 14 }}>🔒 Your data is private. We never share your information.</p>
              </>
            )}
          </div>
        </FadeUp>
      </div>
    </section>
  );
}

/* ─── SERVICES ──────────────────────────────────────────────────── */
function Services() {
  return (
    <section style={{ padding: "90px 40px", background: C.bg }}>
      <div style={{ maxWidth: 1200, margin: "0 auto" }}>
        <FadeUp>
          <div style={{ textAlign: "center", marginBottom: 56 }}>
            <Chip color={C.blue}>Our Services</Chip>
            <h2 style={{ fontFamily: "'Playfair Display', Georgia, serif", fontSize: "clamp(28px, 3.5vw, 44px)", fontWeight: 800, color: C.slate, marginTop: 16, marginBottom: 12, letterSpacing: "-0.02em" }}>Complete Dental Care</h2>
            <p style={{ fontSize: 16, color: C.muted, maxWidth: 480, margin: "0 auto" }}>From routine cleanings to advanced implants — everything your smile needs under one roof.</p>
          </div>
        </FadeUp>
        <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(300px, 1fr))", gap: 20 }}>
          {SERVICES.map((s, i) => (
            <FadeUp key={s.name} delay={i * 0.07}>
              <div style={{ background: "#fff", borderRadius: 20, padding: "28px 24px", border: `1px solid ${C.border}`, transition: "transform 0.3s, box-shadow 0.3s", cursor: "pointer", height: "100%", boxSizing: "border-box" }}
                onMouseEnter={e => { e.currentTarget.style.transform = "translateY(-6px)"; e.currentTarget.style.boxShadow = "0 20px 48px rgba(0,0,0,0.1)"; }}
                onMouseLeave={e => { e.currentTarget.style.transform = ""; e.currentTarget.style.boxShadow = ""; }}>
                <div style={{ fontSize: 36, marginBottom: 16, width: 60, height: 60, borderRadius: 16, background: s.color, display: "flex", alignItems: "center", justifyContent: "center" }}>{s.icon}</div>
                <h3 style={{ fontSize: 18, fontWeight: 700, color: C.slate, marginBottom: 8, fontFamily: "'Playfair Display', Georgia, serif" }}>{s.name}</h3>
                <p style={{ fontSize: 13.5, color: C.muted, lineHeight: 1.65, marginBottom: 20, fontWeight: 400 }}>{s.desc}</p>
                <div style={{ display: "flex", alignItems: "center", justifyContent: "space-between", paddingTop: 16, borderTop: `1px solid ${C.border}` }}>
                  <div style={{ fontSize: 15, fontWeight: 700, color: C.blue, fontFamily: "'Playfair Display', Georgia, serif" }}>{s.price}</div>
                  <a href="#book" style={{ fontSize: 12, fontWeight: 600, color: C.blue, textDecoration: "none", display: "flex", alignItems: "center", gap: 4 }}>Book Now →</a>
                </div>
              </div>
            </FadeUp>
          ))}
        </div>
      </div>
    </section>
  );
}

/* ─── WHY CHOOSE US ─────────────────────────────────────────────── */
function WhyUs() {
  const items = [
    { icon: icons.users, color: C.blue, title: "Experienced Dentists", desc: "Our team of 8 specialists brings 10–15 years of expertise across all dental disciplines." },
    { icon: icons.zap, color: C.teal, title: "Latest Technology", desc: "Digital X-rays, rotary endodontics, laser dentistry, and 3D imaging for precise care." },
    { icon: icons.heart, color: "#F43F5E", title: "Comfortable Environment", desc: "Anxiety-free experience with gentle sedation options, warm decor, and caring staff." },
    { icon: icons.clock, color: "#F59E0B", title: "Emergency Care", desc: "Dental emergencies don't wait. Call us and we'll fit you in the same day — always." },
  ];
  return (
    <section style={{ padding: "90px 40px", background: "#fff" }}>
      <div style={{ maxWidth: 1200, margin: "0 auto" }}>
        <FadeUp>
          <div style={{ textAlign: "center", marginBottom: 56 }}>
            <Chip color={C.teal}>Why SmileFirst</Chip>
            <h2 style={{ fontFamily: "'Playfair Display', Georgia, serif", fontSize: "clamp(28px, 3.5vw, 44px)", fontWeight: 800, color: C.slate, marginTop: 16, marginBottom: 12, letterSpacing: "-0.02em" }}>The Difference You'll Feel</h2>
          </div>
        </FadeUp>
        <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(260px, 1fr))", gap: 20 }}>
          {items.map((it, i) => (
            <FadeUp key={it.title} delay={i * 0.08}>
              <div style={{ padding: "32px 28px", borderRadius: 20, background: C.bg, border: `1px solid ${C.border}`, transition: "transform 0.3s, box-shadow 0.3s" }}
                onMouseEnter={e => { e.currentTarget.style.transform = "translateY(-4px)"; e.currentTarget.style.boxShadow = "0 16px 40px rgba(0,0,0,0.08)"; }}
                onMouseLeave={e => { e.currentTarget.style.transform = ""; e.currentTarget.style.boxShadow = ""; }}>
                <div style={{ width: 52, height: 52, borderRadius: 14, background: `${it.color}15`, border: `1px solid ${it.color}25`, display: "flex", alignItems: "center", justifyContent: "center", color: it.color, marginBottom: 18 }}>
                  <div style={{ width: 24, height: 24 }}>{it.icon}</div>
                </div>
                <h3 style={{ fontSize: 17, fontWeight: 700, color: C.slate, marginBottom: 8, fontFamily: "'Playfair Display', Georgia, serif" }}>{it.title}</h3>
                <p style={{ fontSize: 13.5, color: C.muted, lineHeight: 1.65, fontWeight: 400 }}>{it.desc}</p>
              </div>
            </FadeUp>
          ))}
        </div>
      </div>
    </section>
  );
}

/* ─── DOCTORS ───────────────────────────────────────────────────── */
function Doctors() {
  return (
    <section style={{ padding: "90px 40px", background: `linear-gradient(160deg, ${C.blueL} 0%, #F0FFF9 100%)` }}>
      <div style={{ maxWidth: 1200, margin: "0 auto" }}>
        <FadeUp>
          <div style={{ textAlign: "center", marginBottom: 56 }}>
            <Chip color={C.blue}>Our Specialists</Chip>
            <h2 style={{ fontFamily: "'Playfair Display', Georgia, serif", fontSize: "clamp(28px, 3.5vw, 44px)", fontWeight: 800, color: C.slate, marginTop: 16, marginBottom: 12, letterSpacing: "-0.02em" }}>Meet the Team</h2>
            <p style={{ fontSize: 16, color: C.muted, maxWidth: 420, margin: "0 auto" }}>Highly trained specialists committed to your comfort and the best clinical outcomes.</p>
          </div>
        </FadeUp>
        <div style={{ display: "grid", gridTemplateColumns: "repeat(3, 1fr)", gap: 24 }}>
          {DOCTORS.map((d, i) => (
            <FadeUp key={d.name} delay={i * 0.1}>
              <div style={{ background: "#fff", borderRadius: 24, overflow: "hidden", boxShadow: "0 8px 32px rgba(0,0,0,0.07)", border: `1px solid ${C.border}`, transition: "transform 0.3s, box-shadow 0.3s" }}
                onMouseEnter={e => { e.currentTarget.style.transform = "translateY(-6px)"; e.currentTarget.style.boxShadow = "0 24px 56px rgba(0,0,0,0.12)"; }}
                onMouseLeave={e => { e.currentTarget.style.transform = ""; e.currentTarget.style.boxShadow = "0 8px 32px rgba(0,0,0,0.07)"; }}>
                <div style={{ height: 180, background: `linear-gradient(135deg, ${d.bg}, ${d.bg}99)`, display: "flex", alignItems: "center", justifyContent: "center" }}>
                  <div style={{ width: 88, height: 88, borderRadius: "50%", background: `linear-gradient(135deg, ${C.blue}, ${C.teal})`, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 26, fontWeight: 800, color: "#fff", boxShadow: `0 8px 24px ${C.blue}40` }}>{d.initials}</div>
                </div>
                <div style={{ padding: "22px 24px" }}>
                  <h3 style={{ fontSize: 18, fontWeight: 700, color: C.slate, marginBottom: 4, fontFamily: "'Playfair Display', Georgia, serif" }}>{d.name}</h3>
                  <p style={{ fontSize: 13, color: C.blue, fontWeight: 600, marginBottom: 14 }}>{d.spec}</p>
                  <div style={{ display: "flex", gap: 12 }}>
                    <span style={{ fontSize: 12, fontWeight: 500, color: C.muted, background: C.bg, padding: "4px 10px", borderRadius: 8 }}>🏆 {d.exp}</span>
                    <span style={{ fontSize: 12, fontWeight: 500, color: C.muted, background: C.bg, padding: "4px 10px", borderRadius: 8 }}>⭐ {d.rating}</span>
                  </div>
                </div>
              </div>
            </FadeUp>
          ))}
        </div>
      </div>
    </section>
  );
}

/* ─── TESTIMONIALS ──────────────────────────────────────────────── */
function Testimonials() {
  const [active, setActive] = useState(0);
  useEffect(() => { const t = setInterval(() => setActive(a => (a + 1) % TESTIMONIALS.length), 4000); return () => clearInterval(t); }, []);
  const t = TESTIMONIALS[active];
  return (
    <section style={{ padding: "90px 40px", background: "#fff" }}>
      <div style={{ maxWidth: 900, margin: "0 auto" }}>
        <FadeUp>
          <div style={{ textAlign: "center", marginBottom: 52 }}>
            <Chip color={C.blue}>Patient Stories</Chip>
            <h2 style={{ fontFamily: "'Playfair Display', Georgia, serif", fontSize: "clamp(28px, 3.5vw, 44px)", fontWeight: 800, color: C.slate, marginTop: 16, marginBottom: 12, letterSpacing: "-0.02em" }}>What Our Patients Say</h2>
          </div>
        </FadeUp>
        <FadeUp delay={0.1}>
          <div style={{ background: `linear-gradient(160deg, ${C.blueL} 0%, #F0FFF9 100%)`, borderRadius: 28, padding: "48px 52px", position: "relative", minHeight: 260, transition: "all 0.5s" }}>
            <div style={{ fontSize: 64, fontFamily: "Georgia, serif", color: C.blue, opacity: 0.25, lineHeight: 0.7, marginBottom: 24 }}>"</div>
            <p style={{ fontSize: 17, color: C.slateM, lineHeight: 1.75, marginBottom: 28, fontStyle: "italic", fontWeight: 400 }}>{t.text}</p>
            <div style={{ display: "flex", alignItems: "center", gap: 14 }}>
              <div style={{ width: 52, height: 52, borderRadius: "50%", background: `linear-gradient(135deg, ${C.blue}, ${C.teal})`, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 16, fontWeight: 700, color: "#fff", flexShrink: 0 }}>{t.initials}</div>
              <div>
                <div style={{ fontWeight: 700, color: C.slate, fontSize: 15 }}>{t.name}</div>
                <div style={{ fontSize: 12, color: C.muted }}>{t.location} · {t.treatment}</div>
                <div style={{ color: "#F59E0B", fontSize: 13, marginTop: 2 }}>{"★".repeat(t.rating)}</div>
              </div>
            </div>
          </div>
          <div style={{ display: "flex", justifyContent: "center", gap: 8, marginTop: 24 }}>
            {TESTIMONIALS.map((_, i) => (
              <button key={i} onClick={() => setActive(i)} style={{ width: i === active ? 28 : 8, height: 8, borderRadius: 100, background: i === active ? C.blue : C.border, border: "none", cursor: "pointer", transition: "all 0.3s", padding: 0 }} />
            ))}
          </div>
        </FadeUp>
      </div>
    </section>
  );
}

/* ─── PROCESS ───────────────────────────────────────────────────── */
function Process() {
  const steps = [
    { n: "01", icon: "🦷", title: "Choose Service", desc: "Browse our treatments and select the one that fits your need." },
    { n: "02", icon: "📅", title: "Select Date & Time", desc: "Pick your preferred slot — same-day options often available." },
    { n: "03", icon: "😊", title: "Visit the Clinic", desc: "Walk in, relax, and let our expert team take care of your smile." },
  ];
  return (
    <section style={{ padding: "90px 40px", background: C.bg }}>
      <div style={{ maxWidth: 1100, margin: "0 auto" }}>
        <FadeUp>
          <div style={{ textAlign: "center", marginBottom: 56 }}>
            <Chip color={C.teal}>How It Works</Chip>
            <h2 style={{ fontFamily: "'Playfair Display', Georgia, serif", fontSize: "clamp(28px, 3.5vw, 44px)", fontWeight: 800, color: C.slate, marginTop: 16, marginBottom: 12, letterSpacing: "-0.02em" }}>3 Easy Steps to Your<br />Best Smile</h2>
          </div>
        </FadeUp>
        <div style={{ display: "grid", gridTemplateColumns: "repeat(3, 1fr)", gap: 24, position: "relative" }}>
          {steps.map((s, i) => (
            <FadeUp key={s.n} delay={i * 0.1}>
              <div style={{ textAlign: "center", padding: "36px 28px", background: "#fff", borderRadius: 20, border: `1px solid ${C.border}`, position: "relative" }}>
                <div style={{ position: "absolute", top: -14, left: "50%", transform: "translateX(-50%)", background: `linear-gradient(135deg, ${C.blue}, ${C.teal})`, color: "#fff", fontSize: 12, fontWeight: 800, padding: "4px 14px", borderRadius: 100, letterSpacing: "0.05em" }}>STEP {s.n}</div>
                <div style={{ fontSize: 44, marginBottom: 18, marginTop: 8 }}>{s.icon}</div>
                <h3 style={{ fontSize: 18, fontWeight: 700, color: C.slate, marginBottom: 10, fontFamily: "'Playfair Display', Georgia, serif" }}>{s.title}</h3>
                <p style={{ fontSize: 13.5, color: C.muted, lineHeight: 1.65 }}>{s.desc}</p>
              </div>
            </FadeUp>
          ))}
        </div>
      </div>
    </section>
  );
}

/* ─── FAQ ───────────────────────────────────────────────────────── */
function FAQ() {
  const [open, setOpen] = useState(null);
  return (
    <section style={{ padding: "90px 40px", background: "#fff" }}>
      <div style={{ maxWidth: 760, margin: "0 auto" }}>
        <FadeUp>
          <div style={{ textAlign: "center", marginBottom: 52 }}>
            <Chip color={C.blue}>FAQ</Chip>
            <h2 style={{ fontFamily: "'Playfair Display', Georgia, serif", fontSize: "clamp(28px, 3.5vw, 44px)", fontWeight: 800, color: C.slate, marginTop: 16, letterSpacing: "-0.02em" }}>Common Questions</h2>
          </div>
        </FadeUp>
        <div style={{ display: "flex", flexDirection: "column", gap: 12 }}>
          {FAQS.map((f, i) => (
            <FadeUp key={i} delay={i * 0.06}>
              <div style={{ background: C.bg, borderRadius: 16, border: `1px solid ${open === i ? C.blue + "40" : C.border}`, overflow: "hidden", transition: "border 0.2s" }}>
                <button onClick={() => setOpen(open === i ? null : i)} style={{ width: "100%", padding: "18px 22px", display: "flex", alignItems: "center", justifyContent: "space-between", background: "none", border: "none", cursor: "pointer", textAlign: "left" }}>
                  <span style={{ fontSize: 15, fontWeight: 600, color: C.slate }}>{f.q}</span>
                  <div style={{ color: C.blue, flexShrink: 0, width: 20, height: 20, transition: "transform 0.3s", transform: open === i ? "rotate(180deg)" : "" }}>{icons.chevronDown}</div>
                </button>
                {open === i && (
                  <div style={{ padding: "0 22px 18px", fontSize: 14, color: C.muted, lineHeight: 1.7 }}>{f.a}</div>
                )}
              </div>
            </FadeUp>
          ))}
        </div>
      </div>
    </section>
  );
}

/* ─── FINAL CTA ─────────────────────────────────────────────────── */
function FinalCTA() {
  return (
    <section style={{ padding: "90px 40px", background: `linear-gradient(135deg, ${C.slate} 0%, #1E3A8A 100%)`, textAlign: "center", position: "relative", overflow: "hidden" }}>
      <div style={{ position: "absolute", inset: 0, backgroundImage: `radial-gradient(ellipse 60% 70% at 50% 50%, ${C.blue}20, transparent)`, pointerEvents: "none" }} />
      <FadeUp>
        <div style={{ maxWidth: 600, margin: "0 auto", position: "relative" }}>
          <div style={{ fontSize: 52, marginBottom: 20 }}>😁</div>
          <h2 style={{ fontFamily: "'Playfair Display', Georgia, serif", fontSize: "clamp(30px, 4vw, 52px)", fontWeight: 800, color: "#fff", marginBottom: 16, letterSpacing: "-0.02em" }}>Ready for a Healthier Smile?</h2>
          <p style={{ fontSize: 16, color: "rgba(255,255,255,0.6)", marginBottom: 36, lineHeight: 1.65 }}>Join 5,000+ patients who trust SmileFirst for their dental care. Your first consultation is completely free.</p>
          <div style={{ display: "flex", gap: 12, justifyContent: "center", flexWrap: "wrap" }}>
            <a href="#book" style={{ display: "inline-flex", alignItems: "center", gap: 8, background: `linear-gradient(135deg, ${C.blue}, #38BDF8)`, color: "#fff", fontSize: 15, fontWeight: 700, padding: "16px 32px", borderRadius: 14, textDecoration: "none", boxShadow: `0 8px 28px ${C.blue}50` }}>
              Schedule Appointment Today →
            </a>
            <a href="https://wa.me/919876543210" target="_blank" style={{ display: "inline-flex", alignItems: "center", gap: 8, background: "#25D366", color: "#fff", fontSize: 15, fontWeight: 600, padding: "16px 28px", borderRadius: 14, textDecoration: "none" }}>
              💬 WhatsApp Us
            </a>
          </div>
        </div>
      </FadeUp>
    </section>
  );
}

/* ─── FOOTER ────────────────────────────────────────────────────── */
function Footer() {
  return (
    <footer style={{ background: C.slate, color: "rgba(255,255,255,0.55)", padding: "52px 40px 32px" }}>
      <div style={{ maxWidth: 1200, margin: "0 auto" }}>
        <div style={{ display: "grid", gridTemplateColumns: "2fr 1fr 1fr 1fr", gap: 48, marginBottom: 48 }}>
          <div>
            <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 16 }}>
              <div style={{ width: 36, height: 36, borderRadius: 10, background: `linear-gradient(135deg, ${C.blue}, ${C.teal})`, display: "flex", alignItems: "center", justifyContent: "center" }}><span style={{ fontSize: 18 }}>🦷</span></div>
              <div style={{ fontFamily: "'Playfair Display', Georgia, serif", fontSize: 18, fontWeight: 700, color: "#fff" }}>SmileFirst</div>
            </div>
            <p style={{ fontSize: 13.5, lineHeight: 1.7, maxWidth: 260 }}>Premium dental care for the whole family. Modern technology, compassionate team.</p>
          </div>
          <div>
            <div style={{ fontSize: 12, fontWeight: 700, color: "#fff", letterSpacing: "0.08em", textTransform: "uppercase", marginBottom: 16 }}>Contact</div>
            {[["📞", "+91 98765 43210"], ["✉️", "hello@smilefirst.in"], ["📍", "MG Road, Pune – 411001"]].map(([ic, t]) => (
              <div key={t} style={{ fontSize: 13, marginBottom: 10, display: "flex", gap: 8 }}><span>{ic}</span><span>{t}</span></div>
            ))}
          </div>
          <div>
            <div style={{ fontSize: 12, fontWeight: 700, color: "#fff", letterSpacing: "0.08em", textTransform: "uppercase", marginBottom: 16 }}>Hours</div>
            {[["Mon – Sat", "9 AM – 8 PM"], ["Sunday", "10 AM – 2 PM"], ["Emergency", "24 / 7"]].map(([d, h]) => (
              <div key={d} style={{ fontSize: 13, marginBottom: 10, display: "flex", justifyContent: "space-between", gap: 16 }}><span>{d}</span><span style={{ color: "#fff", fontWeight: 500 }}>{h}</span></div>
            ))}
          </div>
          <div>
            <div style={{ fontSize: 12, fontWeight: 700, color: "#fff", letterSpacing: "0.08em", textTransform: "uppercase", marginBottom: 16 }}>Services</div>
            {SERVICES.slice(0, 5).map(s => (
              <div key={s.name} style={{ fontSize: 13, marginBottom: 10 }}>
                <a href="#book" style={{ color: "rgba(255,255,255,0.55)", textDecoration: "none", transition: "color 0.2s" }}
                  onMouseEnter={e => e.currentTarget.style.color = "#fff"}
                  onMouseLeave={e => e.currentTarget.style.color = "rgba(255,255,255,0.55)"}>{s.name}</a>
              </div>
            ))}
          </div>
        </div>
        <div style={{ borderTop: "1px solid rgba(255,255,255,0.08)", paddingTop: 24, display: "flex", justifyContent: "space-between", alignItems: "center", flexWrap: "wrap", gap: 16 }}>
          <div style={{ fontSize: 12 }}>© 2025 SmileFirst Dental Clinic. All rights reserved.</div>
          <div style={{ display: "flex", gap: 20 }}>
            {["Privacy Policy", "Terms of Service", "Book Appointment"].map(l => (
              <a key={l} href="#" style={{ fontSize: 12, color: "rgba(255,255,255,0.45)", textDecoration: "none" }}>{l}</a>
            ))}
          </div>
        </div>
      </div>
    </footer>
  );
}

/* ─── STICKY MOBILE CTA ─────────────────────────────────────────── */
function StickyCTA() {
  const [scrolled, setScrolled] = useState(false);
  useEffect(() => { const fn = () => setScrolled(window.scrollY > 400); window.addEventListener("scroll", fn); return () => window.removeEventListener("scroll", fn); }, []);
  return (
    <div style={{ position: "fixed", bottom: 20, left: "50%", transform: `translateX(-50%) translateY(${scrolled ? 0 : 80}px)`, zIndex: 200, transition: "transform 0.4s cubic-bezier(0.34,1.56,0.64,1)", display: "flex", gap: 10 }}>
      <a href="#book" style={{ display: "inline-flex", alignItems: "center", gap: 8, background: `linear-gradient(135deg, ${C.blue}, ${C.blueDk})`, color: "#fff", fontSize: 14, fontWeight: 700, padding: "14px 24px", borderRadius: 100, textDecoration: "none", boxShadow: `0 8px 28px ${C.blue}55, 0 2px 8px rgba(0,0,0,0.2)`, whiteSpace: "nowrap" }}>
        📅 Book Appointment
      </a>
      <a href="https://wa.me/919876543210" target="_blank" style={{ display: "inline-flex", alignItems: "center", justifyContent: "center", width: 50, height: 50, borderRadius: "50%", background: "#25D366", boxShadow: "0 8px 24px rgba(37,211,102,0.45)", textDecoration: "none", fontSize: 22 }}>💬</a>
    </div>
  );
}

/* ─── ROOT ──────────────────────────────────────────────────────── */
export default function App() {
  return (
    <>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700;800;900&display=swap');
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; background: #F8FAFF; }
        @keyframes fadeUp { from { opacity:0; transform:translateY(28px); } to { opacity:1; transform:translateY(0); } }
        @keyframes float { 0%,100% { transform:translateY(0); } 50% { transform:translateY(-12px); } }
        @keyframes spin { to { transform:rotate(360deg); } }
        @keyframes blink { 0%,100%{opacity:1}50%{opacity:0.3} }
        @media (max-width: 768px) {
          section > div, footer > div { grid-template-columns: 1fr !important; }
          nav > div > div:first-child + div { display: none; }
        }
      `}</style>
      <Navbar />
      <Hero />
      <BookingForm />
      <Services />
      <WhyUs />
      <Doctors />
      <Testimonials />
      <Process />
      <FAQ />
      <FinalCTA />
      <Footer />
      <StickyCTA />
    </>
  );
}
