import React from "react";

// FirstRespondersFitness_Website.jsx
// Single-file React component (Tailwind CSS classes assumed available in the project)
// IMPORTANT: replace placeholder images and sample stories with your real client photos & stories
// only after you have written consent from each client. Do NOT publish real before/after photos
// without signed permission. This file includes a consent checkbox and an example consent text.

const testimonials = [
  {
    id: 1,
    name: "Client A",
    role: "Firefighter",
    before: "/images/client-a-before.jpg",
    after: "/images/client-a-after.jpg",
    summary:
      "Lost 18 lbs, increased endurance for long shifts, and cut 30s off 1-mile run time in 12 weeks.",
    story:
      "When I started I could barely finish stair climbs with gear. We focused on functional strength, interval conditioning and a pragmatic nutrition plan that worked with my shift schedule. After 3 months I felt more confident on calls and maintained results on my own.",
    consentGiven: false,
  },
  {
    id: 2,
    name: "Client B",
    role: "Paramedic",
    before: "/images/client-b-before.jpg",
    after: "/images/client-b-after.jpg",
    summary:
      "Gained strength and improved recovery — no more nagging lower back pain after 10 weeks.",
    story:
      "We prioritized mobility, posterior-chain strength, and a simple nutrition template tailored to rotating shifts. The program is practical and evidence-based.",
    consentGiven: false,
  },
];

export default function FirstRespondersFitnessWebsite() {
  return (
    <div className="min-h-screen bg-gray-50 text-gray-900">
      {/* Header / Hero */}
      <header className="bg-white shadow">
        <div className="max-w-6xl mx-auto px-6 py-6 flex items-center justify-between">
          <h1 className="text-2xl font-extrabold">RescueFit — Training for First Responders</h1>
          <nav className="space-x-6">
            <a href="#programs" className="hover:underline">Programs</a>
            <a href="#testimonials" className="hover:underline">Success Stories</a>
            <a href="#pricing" className="hover:underline">Pricing</a>
            <a href="#contact" className="bg-indigo-600 text-white px-4 py-2 rounded-lg">Contact</a>
          </nav>
        </div>
      </header>

      <main className="max-w-6xl mx-auto px-6 py-12">
        <section className="grid md:grid-cols-2 gap-8 items-center">
          <div>
            <h2 className="text-4xl font-bold mb-4">Train harder. Recover smarter. Stay ready.</h2>
            <p className="mb-6 text-lg">
              I'm a certified personal trainer, firefighter, and nutritionist who helps first responders
              get stronger, more resilient, and nutritionally prepared for the demands of the job.
            </p>

            <ul className="space-y-3 mb-6">
              <li>• 12-week focused programs for first responders</li>
              <li>• Functional strength, conditioning, and preventative mobility</li>
              <li>• Practical nutrition plans for shift work</li>
              <li>• Goal: self-sufficient clients after 3 months</li>
            </ul>

            <div className="flex gap-4">
              <a href="#contact" className="bg-indigo-600 text-white px-5 py-3 rounded-lg">Book Intake — $250</a>
              <a href="#testimonials" className="px-5 py-3 border rounded-lg">See Results</a>
            </div>

            <div className="mt-6 text-sm text-gray-600">
              <strong>Program pricing:</strong> $250 intake, then $150/mo. Minimum 3 months recommended.
            </div>
          </div>

          <div className="rounded-lg overflow-hidden shadow">
            <img
              src="/images/hero-first-responder.jpg"
              alt="First responders training"
              className="w-full h-80 object-cover"
            />
          </div>
        </section>

        {/* Programs / How it works */}
        <section id="programs" className="mt-12 bg-white p-8 rounded-lg shadow">
          <h3 className="text-2xl font-bold mb-4">How the 12-week program works</h3>
          <ol className="list-decimal list-inside space-y-3">
            <li>
              <strong>Intake ($250):</strong> Movement screen, goal-setting, nutrition baseline, shift schedule
              mapping and a 12-week personalized plan.
            </li>
            <li>
              <strong>Training & Nutrition ($150/mo):</strong> Weekly coaching, weekly programming, and
              nutrition check-ins tailored to shift work.
            </li>
            <li>
              <strong>Graduation (after 3 months):</strong> Transition to a self-maintenance plan and tools
              to stay accountable.
            </li>
          </ol>
        </section>

        {/* Testimonials / Before & After */}
        <section id="testimonials" className="mt-12">
          <h3 className="text-2xl font-bold mb-4">Success Stories — before & after</h3>

          <p className="text-sm text-gray-600 mb-6">
            The images below are placeholders. Replace them with your clients' photos only after obtaining
            written consent. A sample consent checkbox appears with each story in the admin area.
          </p>

          <div className="grid md:grid-cols-2 gap-8">
            {testimonials.map((t) => (
              <article key={t.id} className="bg-white rounded-lg shadow overflow-hidden">
                <div className="grid grid-cols-2">
                  <div className="p-4">
                    <h4 className="font-bold">{t.name} — {t.role}</h4>
                    <p className="text-sm text-gray-600 mt-2">{t.summary}</p>
                    <details className="mt-3 text-sm">
                      <summary className="cursor-pointer underline">Read full story</summary>
                      <p className="mt-2">{t.story}</p>
                    </details>

                    <div className="mt-4 text-xs text-gray-500">
                      <label className="flex items-start gap-3">
                        <input type="checkbox" />
                        <span>
                          I confirm I have written consent to publish these images and this story. (This is a
                          sample checkbox — collect signed consent offline and store it securely.)
                        </span>
                      </label>
                    </div>
                  </div>

                  <div className="relative">
                    <img
                      src={t.before}
                      alt={`${t.name} before`}
                      className="w-full h-48 object-cover border-b"
                      onError={(e) => {
                        e.currentTarget.src = "https://via.placeholder.com/600x400?text=Before";
                      }}
                    />
                    <img
                      src={t.after}
                      alt={`${t.name} after`}
                      className="w-full h-48 object-cover"
                      onError={(e) => {
                        e.currentTarget.src = "https://via.placeholder.com/600x400?text=After";
                      }}
                    />
                  </div>
                </div>
              </article>
            ))}
          </div>

          <div className="mt-6 text-sm text-gray-700">
            <strong>Note:</strong> If you plan to display client photos and stories publicly, collect a signed
            release form with the date and scope of permission (website, social media, ads). Keep releases in a
            secure folder and remove images if a client revokes consent.
          </div>
        </section>

        {/* Pricing */}
        <section id="pricing" className="mt-12 bg-white p-8 rounded-lg shadow">
          <h3 className="text-2xl font-bold mb-4">Pricing</h3>

          <div className="grid md:grid-cols-3 gap-6">
            <div className="p-6 border rounded-lg">
              <h4 className="text-lg font-semibold">Intake</h4>
              <p className="text-3xl font-extrabold mt-4">$250</p>
              <p className="mt-2 text-sm text-gray-600">Comprehensive movement screen + nutrition baseline</p>
