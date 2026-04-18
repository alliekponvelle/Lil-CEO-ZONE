<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Module 27 - The Lil CEO Zone | The Creator Plug Academy</title>
  <style>
    :root {
      --ink: #24192f;
      --muted: #6f6178;
      --panel: #ffffff;
      --gold: #d9a441;
      --gold-soft: #fff2c9;
      --rose: #f05d8a;
      --teal: #18a6a7;
      --violet: #4d2770;
      --violet-deep: #241332;
      --line: #eadfce;
      --shadow: 0 18px 40px rgba(48, 31, 61, 0.14);
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      font-family: Arial, Helvetica, sans-serif;
      color: var(--ink);
      background:
        radial-gradient(circle at 14% 8%, rgba(240, 93, 138, 0.15), transparent 28%),
        radial-gradient(circle at 88% 4%, rgba(24, 166, 167, 0.16), transparent 26%),
        linear-gradient(180deg, #fffaf1 0%, #f8f1e7 45%, #f4ebdd 100%);
      line-height: 1.6;
    }
    a { color: #2c6f91; font-weight: 800; }
    .page { width: min(1120px, calc(100% - 32px)); margin: 0 auto; padding: 28px 0 56px; }
    .hero { background: linear-gradient(135deg, rgba(36, 19, 50, 0.96), rgba(77, 39, 112, 0.92)); color: #fff; border-radius: 8px; padding: 34px; box-shadow: var(--shadow); position: relative; overflow: hidden; }
    .hero:after { content: ""; position: absolute; right: -78px; top: -82px; width: 260px; height: 260px; border: 2px solid rgba(217, 164, 65, 0.36); transform: rotate(20deg); }
    .eyebrow { display: inline-flex; background: rgba(217, 164, 65, 0.18); border: 1px solid rgba(217, 164, 65, 0.45); color: #ffe3a0; border-radius: 8px; padding: 7px 11px; font-size: 13px; font-weight: 800; letter-spacing: 0.08em; text-transform: uppercase; }
    h1, h2, h3 { line-height: 1.15; margin: 0; }
    h1 { max-width: 900px; margin-top: 18px; font-size: clamp(34px, 6vw, 70px); }
    .subtitle { max-width: 880px; margin: 18px 0 0; color: #f6e9d6; font-size: 18px; }
    .quick-links { display: flex; flex-wrap: wrap; gap: 10px; margin-top: 24px; position: relative; z-index: 1; }
    .quick-links a, .copy-button { appearance: none; border: 0; border-radius: 8px; background: var(--gold); color: #241332; cursor: pointer; display: inline-flex; align-items: center; justify-content: center; font-family: inherit; font-size: 14px; font-weight: 900; line-height: 1; min-height: 42px; padding: 12px 14px; text-decoration: none; }
    .quick-links a:hover, .copy-button:hover { background: #f1c761; }
    .hero-grid, .three-col { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-top: 26px; }
    .hero-card { background: rgba(255, 255, 255, 0.1); border: 1px solid rgba(255, 255, 255, 0.18); border-radius: 8px; padding: 18px; min-height: 126px; }
    .hero-card strong { color: #ffe1a1; display: block; font-size: 15px; text-transform: uppercase; letter-spacing: 0.08em; margin-bottom: 8px; }
    .section { margin-top: 24px; background: rgba(255, 255, 255, 0.88); border: 1px solid var(--line); border-radius: 8px; padding: 28px; box-shadow: 0 10px 24px rgba(48, 31, 61, 0.08); }
    .section h2 { color: var(--violet-deep); font-size: clamp(25px, 3vw, 38px); margin-bottom: 12px; }
    .section-intro { max-width: 900px; color: var(--muted); margin: 0 0 20px; }
    .two-col { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; }
    .card { background: var(--panel); border: 1px solid var(--line); border-radius: 8px; padding: 20px; }
    .card h3 { color: var(--violet); font-size: 20px; margin-bottom: 8px; }
    .tag { display: inline-block; border-radius: 8px; padding: 5px 9px; margin-bottom: 12px; background: var(--gold-soft); color: #765210; font-weight: 800; font-size: 12px; text-transform: uppercase; letter-spacing: 0.06em; }
    ul, ol { margin: 10px 0 0 20px; padding: 0; }
    li { margin: 8px 0; }
    .link-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; margin-bottom: 24px; }
    .lesson-link { background: #fff; border: 1px solid var(--line); border-radius: 8px; color: var(--violet-deep); display: block; font-weight: 800; padding: 14px; text-decoration: none; }
    .lesson-link:hover { border-color: var(--gold); box-shadow: 0 8px 20px rgba(48, 31, 61, 0.1); transform: translateY(-1px); }
    .lesson { display: grid; grid-template-columns: 84px 1fr; gap: 16px; border-top: 1px solid var(--line); padding: 20px 0; }
    .lesson:first-of-type { border-top: 0; padding-top: 0; }
    .lesson-number { width: 64px; height: 64px; border-radius: 8px; background: linear-gradient(135deg, var(--violet), var(--rose)); color: #fff; display: grid; place-items: center; font-size: 24px; font-weight: 900; box-shadow: 0 12px 22px rgba(77, 39, 112, 0.22); }
    .lesson-number a { color: #fff; display: grid; height: 100%; place-items: center; text-decoration: none; width: 100%; }
    .callout { border-left: 5px solid var(--gold); background: #fff7dc; padding: 16px 18px; border-radius: 8px; margin-top: 16px; }
    .warning { border-left-color: var(--rose); background: #fff0f5; }
    table { width: 100%; border-collapse: collapse; overflow: hidden; border-radius: 8px; background: #fff; border: 1px solid var(--line); margin-top: 14px; }
    th, td { text-align: left; vertical-align: top; border-bottom: 1px solid var(--line); padding: 14px; }
    th { background: var(--violet-deep); color: #fff; font-size: 13px; text-transform: uppercase; letter-spacing: 0.06em; }
    tr:last-child td { border-bottom: 0; }
    .script-box { background: #241332; color: #fdf5e8; border-radius: 8px; padding: 18px; font-family: "Courier New", Courier, monospace; font-size: 14px; line-height: 1.55; white-space: pre-wrap; }
    .copy-row { align-items: center; display: flex; flex-wrap: wrap; gap: 10px; justify-content: space-between; margin-bottom: 10px; }
    .checklist { list-style: none; margin-left: 0; }
    .checklist li { padding-left: 34px; position: relative; }
    .checklist li:before { content: ""; position: absolute; left: 0; top: 5px; width: 19px; height: 19px; border-radius: 5px; border: 2px solid var(--teal); background: #efffff; }
    .footer { margin-top: 24px; text-align: center; color: var(--muted); font-size: 14px; }
    @media (max-width: 820px) {
      .hero { padding: 24px; }
      .hero-grid, .two-col, .three-col, .link-grid { grid-template-columns: 1fr; }
      .lesson { grid-template-columns: 1fr; }
      table, thead, tbody, th, td, tr { display: block; }
      th { display: none; }
    }
  </style>
</head>
<body>
  <main class="page">
    <section class="hero">
      <span class="eyebrow">Module 27</span>
      <h1>The Lil CEO Zone</h1>
      <p class="subtitle">Teach kids and teens to build, earn, solve problems, understand money, and think like entrepreneurs with age-appropriate projects and parent-supervised safety.</p>
      <nav class="quick-links" aria-label="Quick links">
        <a href="#lessons">Lessons</a>
        <a href="#challenge">30-Day Challenge</a>
        <a href="#copy-tools">Copy Tools</a>
        <a href="#resources">Resource Links</a>
      </nav>
      <div class="hero-grid">
        <div class="hero-card"><strong>For Parents</strong>Money lessons, safe setup, business ideas, and weekly check-ins for raising financially intelligent kids.</div>
        <div class="hero-card"><strong>For Ages 8-18</strong>Simple business models, teen freelance skills, digital products, content creation, and first-customer practice.</div>
        <div class="hero-card"><strong>Main Result</strong>A practical family roadmap for building confidence, income skills, and entrepreneurial thinking early.</div>
      </div>
    </section>

    <section class="section" id="welcome">
      <h2>Welcome to Module 27</h2>
      <p class="section-intro">The Lil CEO Zone plants seeds that can grow for a lifetime. It is built for parents and guardians who want to teach real money skills, and for young people who are ready to start their own thing with guidance.</p>
      <div class="callout warning"><strong>Safety first:</strong> kids and teens need parent or guardian supervision for online accounts, money movement, customer communication, public posting, and business transactions. This module is educational, not legal, tax, or investment advice.</div>
    </section>

    <section class="section" id="lessons">
      <h2>Lessons</h2>
      <div class="link-grid">
        <a class="lesson-link" href="#lesson-1">1. Why start young</a>
        <a class="lesson-link" href="#lesson-2">2. Money basics for kids</a>
        <a class="lesson-link" href="#lesson-3">3. First business ideas</a>
        <a class="lesson-link" href="#lesson-4">4. Digital business safety</a>
        <a class="lesson-link" href="#lesson-5">5. Teen roadmap</a>
        <a class="lesson-link" href="#lesson-6">6. Freelance skills</a>
        <a class="lesson-link" href="#lesson-7">7. Teen content creation</a>
        <a class="lesson-link" href="#lesson-8">8. Financial literacy through experience</a>
        <a class="lesson-link" href="#lesson-9">9. Lil CEO toolkit</a>
        <a class="lesson-link" href="#lesson-10">10. Creator economy</a>
        <a class="lesson-link" href="#lesson-11">11. Parent support</a>
        <a class="lesson-link" href="#lesson-12">12. Lil CEO niche content</a>
        <a class="lesson-link" href="#challenge">13. 30-Day family challenge</a>
      </div>

      <article class="lesson" id="lesson-1">
        <div class="lesson-number"><a href="#lesson-1">1</a></div>
        <div>
          <h3>Why Entrepreneurship Education Starts Young</h3>
          <p>Schools teach useful skills like following instructions, studying, and being on time. But most students still graduate without knowing how money works, how to create value, how to start a business, how to invest, or how to think independently about income.</p>
          <h4>Why starting young matters</h4>
          <ul>
            <li>Kids ages 8-14 are naturally creative and have not been discouraged out of their ideas yet.</li>
            <li>Teens who earn money early often develop confidence, responsibility, and work ethic.</li>
            <li>Young entrepreneurs practice problem-solving, communication, planning, and resilience.</li>
            <li>Habits formed between ages 10-18 can shape the next 50 years.</li>
          </ul>
          <h4>What Lil CEO teaches</h4>
          <ul>
            <li>Money fundamentals: earn, save, spend, invest, give.</li>
            <li>Business thinking: solve problems, serve customers, create value.</li>
            <li>Digital skills: online safety, content, digital products, basic design.</li>
            <li>Real-world projects that can generate actual income.</li>
            <li>Mindset: ownership, growth, creativity, and responsibility.</li>
          </ul>
        </div>
      </article>

      <article class="lesson" id="lesson-2">
        <div class="lesson-number"><a href="#lesson-2">2</a></div>
        <div>
          <h3>Money Basics for Kids Ages 8-12</h3>
          <p>Before a child can build a business, they need to understand the purpose of money. Make the lessons visual, simple, and connected to real choices.</p>
          <h4>The 4 Buckets System</h4>
          <table>
            <thead><tr><th>Bucket</th><th>Suggested %</th><th>Purpose</th></tr></thead>
            <tbody>
              <tr><td>Spend</td><td>40%</td><td>Things they want or need now.</td></tr>
              <tr><td>Save</td><td>30%</td><td>Short-term goals like a toy, game, trip, or equipment.</td></tr>
              <tr><td>Invest</td><td>20%</td><td>Long-term growth or reinvesting into a business idea.</td></tr>
              <tr><td>Give</td><td>10%</td><td>Donating, helping others, or supporting community needs.</td></tr>
            </tbody>
          </table>
          <div class="callout">Use jars, envelopes, or a simple tracker. Every allowance, birthday gift, or earned dollar gets divided so the habit becomes physical and memorable.</div>
          <div class="two-col">
            <div class="card">
              <h3>Ages 8-10</h3>
              <ul>
                <li>Money is earned by providing value.</li>
                <li>Spending vs. saving.</li>
                <li>Needs vs. wants.</li>
                <li>Prices reflect work, materials, and value.</li>
              </ul>
            </div>
            <div class="card">
              <h3>Ages 11-12</h3>
              <ul>
                <li>Banking basics.</li>
                <li>How businesses make money.</li>
                <li>Simple budgeting.</li>
                <li>Problem-solving business ideas.</li>
              </ul>
            </div>
          </div>
        </div>
      </article>

      <article class="lesson" id="lesson-3">
        <div class="lesson-number"><a href="#lesson-3">3</a></div>
        <div>
          <h3>First Business Ideas for Kids Ages 8-13</h3>
          <p>Kids learn by doing. Keep the first business simple, local, safe, and easy to explain.</p>
          <table>
            <thead><tr><th>Service Business</th><th>Age Range</th><th>Earning Potential</th></tr></thead>
            <tbody>
              <tr><td>Lawn mowing or yard work</td><td>10+</td><td>$15-$40/yard</td></tr>
              <tr><td>Dog walking or pet sitting</td><td>10+</td><td>$10-$20/walk</td></tr>
              <tr><td>Car washing</td><td>8+</td><td>$10-$20/car</td></tr>
              <tr><td>Homework help or tutoring</td><td>11+</td><td>$10-$20/hour</td></tr>
              <tr><td>Babysitting with certification</td><td>12+</td><td>$10-$15/hour</td></tr>
              <tr><td>Tech help for seniors/neighbors</td><td>11+</td><td>$10-$20/hour</td></tr>
              <tr><td>Holiday decoration help</td><td>9+</td><td>$20-$50/job</td></tr>
            </tbody>
          </table>
          <table>
            <thead><tr><th>Product Business</th><th>Age Range</th><th>Notes</th></tr></thead>
            <tbody>
              <tr><td>Baked goods</td><td>8+</td><td>Adult supervision and local cottage food rules may apply.</td></tr>
              <tr><td>Handmade jewelry</td><td>9+</td><td>Sell to family, neighbors, or craft fairs.</td></tr>
              <tr><td>Slime or sensory products</td><td>8+</td><td>Safety and ingredients must be supervised.</td></tr>
              <tr><td>Candles or bath products</td><td>12+</td><td>Requires extra safety and labeling supervision.</td></tr>
              <tr><td>Art or custom drawings</td><td>8+</td><td>Commissions from family and community.</td></tr>
              <tr><td>Greeting cards</td><td>9+</td><td>Can sell locally or online through a parent account.</td></tr>
            </tbody>
          </table>
          <h4>First-customer path</h4>
          <ol>
            <li>Ask what they like to do and what they are good at.</li>
            <li>Ask what people nearby need help with.</li>
            <li>Identify 5 potential first customers.</li>
            <li>Practice the pitch.</li>
            <li>Track income, expenses, and profit.</li>
          </ol>
        </div>
      </article>

      <article class="lesson" id="lesson-4">
        <div class="lesson-number"><a href="#lesson-4">4</a></div>
        <div>
          <h3>Digital Business for Kids and Teens</h3>
          <div class="callout warning"><strong>Safety first:</strong> children under 13 are protected by special privacy rules online. Most online accounts, shops, communications, payments, and public content should be parent-managed or parent-supervised. Do not share school names, addresses, private schedules, full personal details, or customer messages publicly.</div>
          <p>COPPA is a U.S. children's privacy law that applies to certain websites and online services collecting personal information from children under 13. Parents should understand platform rules before creating accounts or letting children sell or post online.</p>
          <h4>Parent-supervised digital ideas</h4>
          <ul>
            <li><strong>Printables and digital products:</strong> coloring pages, activity sheets, worksheets, custom art, and planners sold through a parent-managed shop.</li>
            <li><strong>YouTube channel:</strong> family-friendly projects, STEM, cooking, art tutorials, gaming, book reviews, or toy reviews with parent management.</li>
            <li><strong>TikTok or Reels:</strong> educational, art, cooking, comedy, or tutorials with parent-controlled posting and comments.</li>
            <li><strong>Canva templates:</strong> wallpapers, printables, cards, or teen-friendly templates under parent supervision.</li>
            <li><strong>Online tutoring:</strong> teens who excel in a subject can tutor younger students with parent awareness and safe communication rules.</li>
          </ul>
          <p><a href="https://www.ftc.gov/business-guidance/resources/childrens-online-privacy-protection-rule-not-just-kids-sites" target="_blank" rel="noopener">FTC COPPA guidance</a> | <a href="https://support.google.com/youtube/answer/10315824" target="_blank" rel="noopener">YouTube supervised accounts for pre-teens</a> | <a href="https://support.google.com/youtubekids/answer/15253498" target="_blank" rel="noopener">YouTube supervised experiences for teens</a></p>
        </div>
      </article>

      <article class="lesson" id="lesson-5">
        <div class="lesson-number"><a href="#lesson-5">5</a></div>
        <div>
          <h3>Teen Entrepreneur Roadmap Ages 14-18</h3>
          <p>Teenagers are capable of building real businesses. The goal is to turn their interests into a simple offer, find the first customer, track money, and grow responsibly.</p>
          <ol>
            <li><strong>Identify strengths:</strong> What do people ask them about? What could they teach? What problem do they notice?</li>
            <li><strong>Choose a model:</strong> freelance services, digital products, content creation, reselling, or skill-based gigs.</li>
            <li><strong>Get the first customer:</strong> start with people who already know and trust them, then use testimonials.</li>
            <li><strong>Separate money:</strong> use a parent-supported teen bank account or tracking system.</li>
            <li><strong>Track and grow:</strong> use a spreadsheet for income, expenses, profit, and goals.</li>
          </ol>
          <div class="callout">The first sale builds confidence. Keep the first offer simple enough that the teen can deliver it well.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-6">
        <div class="lesson-number"><a href="#lesson-6">6</a></div>
        <div>
          <h3>Freelance Skills Teens Can Learn and Sell Today</h3>
          <p>Teens grew up digital, which gives them an advantage. Many skills they use casually are valuable to local businesses, creators, and community organizations.</p>
          <table>
            <thead><tr><th>Skill</th><th>Starting Tool</th><th>Offer Ideas</th></tr></thead>
            <tbody>
              <tr><td>Graphic design</td><td>Canva, then Adobe tools</td><td>Social graphics, flyers, logos, brand kits.</td></tr>
              <tr><td>Video editing</td><td>CapCut, DaVinci Resolve</td><td>Short-form edits, YouTube edits, captions, clips.</td></tr>
              <tr><td>Social media management</td><td>Instagram, TikTok, Canva, schedulers</td><td>Posting, engagement, content calendars for local businesses.</td></tr>
              <tr><td>Photography</td><td>Smartphone, Lightroom Mobile</td><td>Portraits, product photos, event photos, preset packs.</td></tr>
              <tr><td>Copywriting</td><td>Google Docs, practice prompts</td><td>Captions, blog posts, product descriptions, emails.</td></tr>
              <tr><td>Website building</td><td>Wix, Squarespace, Carrd</td><td>Simple sites for small businesses and personal brands.</td></tr>
            </tbody>
          </table>
          <h4>Where teens can find clients</h4>
          <ul>
            <li>Local businesses in the community.</li>
            <li>Parents' networks and family connections.</li>
            <li>Instagram or TikTok portfolio content.</li>
            <li>Nextdoor and community Facebook groups with parent supervision.</li>
            <li>Freelance marketplaces, only when the platform age rules allow it and a parent approves.</li>
          </ul>
        </div>
      </article>

      <article class="lesson" id="lesson-7">
        <div class="lesson-number"><a href="#lesson-7">7</a></div>
        <div>
          <h3>Content Creation as a Teen Business</h3>
          <p>Content creation can be a natural business path for teens, but it needs intention and safety. The goal is not random posting. The goal is building a useful body of work around a clear niche.</p>
          <h4>Niches that work well for teen creators</h4>
          <ul>
            <li>Student life, study tips, school hacks, and college prep.</li>
            <li>Teen finance, saving money, first jobs, earning as a teen.</li>
            <li>Art, gaming, sports, music, fashion, or beauty.</li>
            <li>Education, tutoring content, and subject explainers.</li>
            <li>Day in my life as a teen entrepreneur.</li>
            <li>Thrift flipping, reselling, teen cooking, STEM, robotics, or coding.</li>
          </ul>
          <h4>Audience-building basics</h4>
          <ol>
            <li>Pick one platform to start.</li>
            <li>Post consistently: 3-5 times weekly for short-form or 1-2 times weekly for YouTube.</li>
            <li>Stay in the niche.</li>
            <li>Reply to comments safely and with parent awareness.</li>
            <li>Study what performs and make more of what works.</li>
          </ol>
          <h4>Monetization options</h4>
          <ul>
            <li>Brand deals and sponsorships once an audience exists.</li>
            <li>Affiliate marketing with clear disclosures and parent review.</li>
            <li>Digital products like guides, templates, presets, or checklists.</li>
            <li>YouTube ad revenue when platform requirements are met.</li>
            <li>Merch or print on demand through parent-managed accounts.</li>
          </ul>
        </div>
      </article>

      <article class="lesson" id="lesson-8">
        <div class="lesson-number"><a href="#lesson-8">8</a></div>
        <div>
          <h3>Teaching Financial Literacy Through Real Experience</h3>
          <p>The best financial education is lived. Give kids small, safe experiences with earning, deciding, saving, and learning from outcomes.</p>
          <div class="two-col">
            <div class="card">
              <h3>Family Job Board</h3>
              <p>Move from flat allowance to task-based earning. Add tasks and prices: empty dishwasher, vacuum, wash car, mow lawn, organize pantry, or help with a garage sale.</p>
            </div>
            <div class="card">
              <h3>Pay Yourself First</h3>
              <p>When a child earns money, the first 20-30% goes to savings before spending. Make saving an automatic reflex.</p>
            </div>
            <div class="card">
              <h3>Entrepreneur Challenge</h3>
              <p>Give a child or teen a small starting budget, such as $20, and challenge them to safely turn it into more within a month.</p>
            </div>
            <div class="card">
              <h3>Investment Introduction</h3>
              <p>For teens, parents can explore custodial accounts or a Roth IRA when the teen has earned income. Confirm rules with official resources and a financial professional.</p>
            </div>
          </div>
          <h4>Conversation questions</h4>
          <ul>
            <li>Where does money come from in our family?</li>
            <li>What does it cost to keep the lights on each month?</li>
            <li>If you had $1,000, what would you do with it and why?</li>
            <li>What is the difference between an asset and a liability?</li>
            <li>Why do some people have more money than others?</li>
          </ul>
        </div>
      </article>

      <article class="lesson" id="lesson-9">
        <div class="lesson-number"><a href="#lesson-9">9</a></div>
        <div>
          <h3>The Lil CEO Toolkit</h3>
          <div class="two-col">
            <div class="card">
              <h3>Books and Learning</h3>
              <ul>
                <li>Rich Dad Poor Dad for Teens.</li>
                <li>The Lemonade War.</li>
                <li>Kid Start-Up.</li>
                <li>How to Turn $100 into $1,000,000.</li>
                <li>Khan Academy personal finance and economics.</li>
                <li>Junior Achievement, NFTE, and Biz Kid$ resources.</li>
              </ul>
            </div>
            <div class="card">
              <h3>Tools</h3>
              <ul>
                <li>Canva for design.</li>
                <li>CapCut for video editing.</li>
                <li>Google Docs, Sheets, and Slides for planning.</li>
                <li>Wave or spreadsheets for simple tracking with parent supervision.</li>
                <li>Notion for goals, ideas, and business planning.</li>
              </ul>
            </div>
          </div>
          <h4>Competitions and programs</h4>
          <ul>
            <li>DECA.</li>
            <li>Future Business Leaders of America.</li>
            <li>Young Entrepreneurs Academy.</li>
            <li>Local Shark Tank-style school competitions.</li>
            <li>4-H entrepreneurship programs.</li>
          </ul>
        </div>
      </article>

      <article class="lesson" id="lesson-10">
        <div class="lesson-number"><a href="#lesson-10">10</a></div>
        <div>
          <h3>Teaching the Creator Economy to the Next Generation</h3>
          <p>The creator economy means people can build audiences around content, products, or services and earn directly from that audience or from companies that want to reach it.</p>
          <ol>
            <li><strong>Consume intentionally:</strong> ask how a creator makes money, who watches, and what problem they solve.</li>
            <li><strong>Create for a purpose:</strong> make content for a specific person, not everybody.</li>
            <li><strong>Build, do not just post:</strong> a post is a moment; a business is a system.</li>
            <li><strong>Own your audience:</strong> teach email lists, communities, and not relying only on one platform.</li>
            <li><strong>Stack income streams:</strong> content plus products plus affiliates plus community.</li>
          </ol>
        </div>
      </article>

      <article class="lesson" id="lesson-11">
        <div class="lesson-number"><a href="#lesson-11">11</a></div>
        <div>
          <h3>For Parents: How to Support Your Lil CEO</h3>
          <p>Your support matters. How you respond to a child's business ideas shapes whether they keep going.</p>
          <div class="two-col">
            <div class="card">
              <h3>What Helps</h3>
              <ul>
                <li>Take their ideas seriously.</li>
                <li>Help with logistics without taking over.</li>
                <li>Celebrate effort and learning, not just profit.</li>
                <li>Let them experience failure safely.</li>
                <li>Connect them with young entrepreneur communities.</li>
                <li>Share your own money lessons and mistakes.</li>
              </ul>
            </div>
            <div class="card">
              <h3>What Hurts</h3>
              <ul>
                <li>Dismissing ideas too quickly.</li>
                <li>Doing everything for them.</li>
                <li>Making failure feel like catastrophe.</li>
                <li>Projecting your own money fears onto them.</li>
                <li>Comparing them to other kids.</li>
              </ul>
            </div>
          </div>
          <div class="callout">You are the investor, advisor, and safety net, not the CEO. Their job is to build. Your job is to create a safe environment for learning.</div>
        </div>
      </article>

      <article class="lesson" id="lesson-12">
        <div class="lesson-number"><a href="#lesson-12">12</a></div>
        <div>
          <h3>Content Ideas for Teaching the Lil CEO Niche</h3>
          <p>If you are building a brand around financial literacy for kids or teen entrepreneurship, this niche has strong content and product potential.</p>
          <div class="two-col">
            <div class="card">
              <h3>Social Content Ideas</h3>
              <ul>
                <li>What I taught my 10-year-old about money this week.</li>
                <li>How my teen made their first $100.</li>
                <li>3 business ideas for kids under 12.</li>
                <li>Why I give my kids commission instead of allowance.</li>
                <li>Things I wish someone taught me about money at 16.</li>
                <li>Age-by-age money lessons that work.</li>
              </ul>
            </div>
            <div class="card">
              <h3>Products That Sell</h3>
              <ul>
                <li>Kids money workbooks.</li>
                <li>Teen entrepreneur starter guides.</li>
                <li>Family finance conversation cards.</li>
                <li>Printable business plan templates for kids.</li>
                <li>My First Budget printable.</li>
                <li>Kids savings tracker.</li>
                <li>Teen freelancer starter kit.</li>
              </ul>
            </div>
          </div>
          <h4>Where this content thrives</h4>
          <ul>
            <li>TikTok for parenting finance and relatable money lessons.</li>
            <li>Pinterest for printables and family activity ideas.</li>
            <li>Instagram for family content and real talk.</li>
            <li>YouTube for longer how-we-teach-money content.</li>
          </ul>
        </div>
      </article>
    </section>

    <section class="section" id="challenge">
      <h2>The Lil CEO Zone: 30-Day Family Challenge</h2>
      <p class="section-intro">Use this challenge at home, in a classroom, or as a parent-led activity to turn money and entrepreneurship into real experience.</p>
      <table>
        <thead><tr><th>Day</th><th>Action</th></tr></thead>
        <tbody>
          <tr><td>1</td><td>Have the money conversation: where does money come from in our family?</td></tr>
          <tr><td>2</td><td>Set up the 4 Bucket system.</td></tr>
          <tr><td>3</td><td>Brainstorm business ideas together with no wrong answers.</td></tr>
          <tr><td>4</td><td>Research one idea the child is excited about.</td></tr>
          <tr><td>5</td><td>Identify 5 potential first customers.</td></tr>
          <tr><td>6</td><td>Practice the pitch together.</td></tr>
          <tr><td>7</td><td>Celebrate the planning and take the idea seriously.</td></tr>
          <tr><td>8</td><td>Prepare the first product, service offer, or content piece.</td></tr>
          <tr><td>9</td><td>Make the first offer to a real potential customer.</td></tr>
          <tr><td>10</td><td>Set up simple income tracking.</td></tr>
          <tr><td>11</td><td>Open or choose a savings system for business income.</td></tr>
          <tr><td>12-13</td><td>Deliver the first product or service.</td></tr>
          <tr><td>14</td><td>Count the first earnings together and celebrate.</td></tr>
          <tr><td>15</td><td>Ask the first customer for feedback and a referral.</td></tr>
          <tr><td>16</td><td>Create the next product or line up the next client.</td></tr>
          <tr><td>17</td><td>Introduce the Pay Yourself First rule.</td></tr>
          <tr><td>18</td><td>Research one young entrepreneur success story.</td></tr>
          <tr><td>19</td><td>Watch a business video or read an entrepreneur book chapter.</td></tr>
          <tr><td>20</td><td>Apply one lesson learned to the business.</td></tr>
          <tr><td>21</td><td>Hold a weekly business check-in.</td></tr>
          <tr><td>22</td><td>Divide earnings using the 4 Buckets.</td></tr>
          <tr><td>23</td><td>Invest or reinvest a small amount safely with parent guidance.</td></tr>
          <tr><td>24</td><td>Set a 90-day business goal.</td></tr>
          <tr><td>25</td><td>Research one skill to learn that would grow the business.</td></tr>
          <tr><td>26</td><td>Create something new: second product, new service, or content piece.</td></tr>
          <tr><td>27</td><td>Share what was built safely.</td></tr>
          <tr><td>28-30</td><td>Reflect, document lessons learned, and plan the next phase.</td></tr>
        </tbody>
      </table>
    </section>

    <section class="section" id="copy-tools">
      <h2>Copy Tools</h2>
      <p class="section-intro">Use these templates for family business planning, teen business ideas, and parent check-ins.</p>
      <div class="copy-row">
        <h3>Lil CEO Business Idea Builder</h3>
        <button class="copy-button" data-copy="idea-template">Copy</button>
      </div>
      <div class="script-box" id="idea-template">I like:
[Interests]

I am good at:
[Skills]

People around me need help with:
[Problems]

My first business idea:
[Idea]

My first 5 possible customers:
1.
2.
3.
4.
5.</div>

      <div class="copy-row" style="margin-top: 18px;">
        <h3>Weekly Parent Check-In</h3>
        <button class="copy-button" data-copy="checkin-template">Copy</button>
      </div>
      <div class="script-box" id="checkin-template">What worked this week?
What did not work?
What did you learn?
How much money came in?
What expenses did you have?
What is one thing you want to try next week?
How can I support you without taking over?</div>

      <div class="copy-row" style="margin-top: 18px;">
        <h3>First Pitch Script</h3>
        <button class="copy-button" data-copy="pitch-template">Copy</button>
      </div>
      <div class="script-box" id="pitch-template">Hi, my name is [Name]. I am starting a small business helping people with [service/product]. I can help you by [result]. Would you like to try it for [price]?</div>
    </section>

    <section class="section" id="checklist">
      <h2>Lil CEO Quick Reference</h2>
      <div class="two-col">
        <div class="card">
          <h3>Family Setup Checklist</h3>
          <ul class="checklist">
            <li>4 Bucket system created.</li>
            <li>Business idea chosen.</li>
            <li>Parent safety rules discussed.</li>
            <li>First 5 customers identified.</li>
            <li>Pitch practiced.</li>
            <li>Income tracker created.</li>
            <li>Weekly check-in scheduled.</li>
          </ul>
        </div>
        <div class="card">
          <h3>Safety Checklist</h3>
          <ul class="checklist">
            <li>Parent manages or reviews online accounts.</li>
            <li>No address, school, or private schedule shared online.</li>
            <li>Customer messages reviewed by parent.</li>
            <li>Payments tracked transparently.</li>
            <li>Affiliate or sponsored content disclosed clearly.</li>
            <li>Platform age rules checked before signup.</li>
          </ul>
        </div>
      </div>
      <div class="callout"><strong>Core belief:</strong> the most powerful thing you can give a child is the belief that they can create value, solve problems, and build something from nothing.</div>
    </section>

    <section class="section" id="resources">
      <h2>Resource Links</h2>
      <div class="three-col">
        <div class="card">
          <h3>Kids Online Safety</h3>
          <p><a href="https://www.ftc.gov/business-guidance/resources/childrens-online-privacy-protection-rule-not-just-kids-sites" target="_blank" rel="noopener">FTC: COPPA guidance</a></p>
          <p><a href="https://support.google.com/youtube/answer/10315824" target="_blank" rel="noopener">YouTube: pre-teen supervised accounts</a></p>
          <p><a href="https://support.google.com/youtubekids/answer/15253498" target="_blank" rel="noopener">YouTube: teen supervised experiences</a></p>
        </div>
        <div class="card">
          <h3>Disclosures</h3>
          <p><a href="https://www.ftc.gov/influencers" target="_blank" rel="noopener">FTC: Disclosures 101 for influencers</a></p>
          <p><a href="https://www.ftc.gov/business-guidance/advertising-marketing/endorsements-influencers-reviews" target="_blank" rel="noopener">FTC: Endorsements, influencers, and reviews</a></p>
        </div>
        <div class="card">
          <h3>Money and Investing</h3>
          <p><a href="https://www.investor.gov/introduction-investing/investing-basics/glossary/custodial-account" target="_blank" rel="noopener">Investor.gov: custodial account</a></p>
          <p><a href="https://www.irs.gov/retirement-plans/roth-iras" target="_blank" rel="noopener">IRS: Roth IRAs</a></p>
        </div>
      </div>
    </section>

    <footer class="footer">
      <p>Module 27 - The Creator Plug Academy | Next: Module 28 - Glam Business Suite</p>
    </footer>
  </main>

  <script>
    document.querySelectorAll("[data-copy]").forEach((button) => {
      button.addEventListener("click", async () => {
        const target = document.getElementById(button.getAttribute("data-copy"));
        if (!target) return;
        await navigator.clipboard.writeText(target.innerText.trim());
        const original = button.innerText;
        button.innerText = "Copied";
        setTimeout(() => { button.innerText = original; }, 1600);
      });
    });
  </script>
</body>
</html>
