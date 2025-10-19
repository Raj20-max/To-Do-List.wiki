<html>
<body>
<!--StartFragment--><h1 data-start="250" data-end="286">🧭 <strong data-start="255" data-end="286">Smart To-Do List App — Wiki</strong></h1>
<p data-start="288" data-end="458">Welcome to the <strong data-start="303" data-end="320">official Wiki</strong> of the <strong data-start="328" data-end="352">Smart To-Do List App</strong> 📝<br data-start="355" data-end="358">
This document gives a full overview of the project — from concept to features, setup, and usage 🚀</p>
<hr data-start="460" data-end="463">
<h2 data-start="465" data-end="490">🌟 <strong data-start="471" data-end="490">1. Introduction</strong></h2>
<p data-start="491" data-end="865">The <strong data-start="495" data-end="519">Smart To-Do List App</strong> is a simple yet powerful web-based task manager built using <strong data-start="580" data-end="588">HTML</strong>, <strong data-start="590" data-end="597">CSS</strong>, and <strong data-start="603" data-end="617">JavaScript</strong>.<br data-start="618" data-end="621">
It helps users manage their daily tasks effectively by allowing them to <strong data-start="693" data-end="700">add</strong>, <strong data-start="702" data-end="710">edit</strong>, <strong data-start="712" data-end="722">delete</strong>, and <strong data-start="728" data-end="754">mark tasks as complete</strong> ✅.<br data-start="757" data-end="760">
All data is stored locally using <strong data-start="793" data-end="809">LocalStorage</strong>, ensuring tasks remain saved even after page reloads.</p>
<blockquote data-start="867" data-end="951">
<p data-start="869" data-end="951">🎯 <em data-start="872" data-end="879">Goal:</em> To build a clean, responsive, and beginner-friendly productivity app.</p>
</blockquote>
<hr data-start="953" data-end="956">
<h2 data-start="958" data-end="988">⚙️ <strong data-start="964" data-end="988">2. Technologies Used</strong></h2>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">

Tech | Description
-- | --
🌐 HTML | Provides structure and layout
🎨 CSS | Handles design and styling
⚙️ JavaScript | Manages interactivity and task logic
💾 LocalStorage | Stores data on the browser for persistence

</div></div>
<hr data-start="1259" data-end="1262">
<h2 data-start="1264" data-end="1290">💡 <strong data-start="1270" data-end="1290">3. Core Features</strong></h2>
<ul data-start="1291" data-end="1513">
<li data-start="1291" data-end="1320">
<p data-start="1293" data-end="1320">✅ Add new tasks instantly</p>
</li>
<li data-start="1321" data-end="1362">
<p data-start="1323" data-end="1362">🧹 Delete completed or unwanted tasks</p>
</li>
<li data-start="1363" data-end="1388">
<p data-start="1365" data-end="1388">🧠 Edit tasks anytime</p>
</li>
<li data-start="1389" data-end="1427">
<p data-start="1391" data-end="1427">💾 Automatic save via LocalStorage</p>
</li>
<li data-start="1428" data-end="1472">
<p data-start="1430" data-end="1472">📱 Fully responsive for mobile &amp; desktop</p>
</li>
<li data-start="1473" data-end="1513">
<p data-start="1475" data-end="1513">🎨 Minimal UI with smooth animations</p>
</li>
</ul>
<hr data-start="1515" data-end="1518">
<h2 data-start="1520" data-end="1553">🚀 <strong data-start="1526" data-end="1553">4. Installation &amp; Setup</strong></h2>
<p data-start="1554" data-end="1597">Follow these simple steps to get started:</p>
<pre class="overflow-visible!" data-start="1598" data-end="1806"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-bash"><span><span>1️⃣ Clone this repository  
   git </span><span><span class="hljs-built_in">clone</span></span><span> https://github.com/Raj20-max/todo-list-app.git  

2️⃣ Open the folder  
   </span><span><span class="hljs-built_in">cd</span></span><span> todo-list-app  

3️⃣ Launch the app  
   Open index.html </span><span><span class="hljs-keyword">in</span></span><span> your browser  
</span></span></code></div></div></pre>
<blockquote data-start="1807" data-end="1843">
<p data-start="1809" data-end="1843">Boom 💥 your To-Do List is live!</p>
</blockquote>
<hr data-start="1845" data-end="1848">
<h2 data-start="1850" data-end="1877">🧩 <strong data-start="1856" data-end="1877">5. File Structure</strong></h2>
<pre class="overflow-visible!" data-start="1878" data-end="2077"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre!"><span><span>📁 To-Do-List-App/
 ┣ 📄 index.html      </span><span><span class="hljs-comment"># Main HTML file</span></span><span>
 ┣ 🎨 style.css       </span><span><span class="hljs-comment"># CSS styling</span></span><span>
 ┣ ⚙️ script.js       </span><span><span class="hljs-comment"># JS logic for tasks</span></span><span>
 ┗ 📁 assets/         </span><span><span class="hljs-comment"># (Optional) icons, images, etc.</span></span><span>
</span></span></code></div></div></pre>
<hr data-start="2079" data-end="2082">
<h2 data-start="2084" data-end="2109">🧠 <strong data-start="2090" data-end="2109">6. How It Works</strong></h2>
<p data-start="2110" data-end="2358">1️⃣ User adds a task in the input box.<br data-start="2148" data-end="2151">
2️⃣ The app dynamically updates the task list using <strong data-start="2203" data-end="2223">DOM manipulation</strong>.<br data-start="2224" data-end="2227">
3️⃣ All tasks are stored in <strong data-start="2255" data-end="2271">LocalStorage</strong> (no backend needed).<br data-start="2292" data-end="2295">
4️⃣ When the page reloads, tasks auto-load from LocalStorage.</p>
<hr data-start="2360" data-end="2363">
<h2 data-start="2365" data-end="2397">🌈 <strong data-start="2371" data-end="2397">7. Future Improvements</strong></h2>
<p data-start="2398" data-end="2537">🚀 Add task categories or priorities<br data-start="2434" data-end="2437">
📅 Add due dates or reminders<br data-start="2466" data-end="2469">
🌙 Dark mode toggle<br data-start="2488" data-end="2491">
🧭 Sync with online storage or account login</p>
<hr data-start="2539" data-end="2542">
<h2 data-start="2544" data-end="2573">❤️ <strong data-start="2550" data-end="2573">8. Author &amp; Credits</strong></h2>
<p data-start="2574" data-end="2662">👨‍💻 Developed by <strong data-start="2593" data-end="2600">Raj</strong><br data-start="2600" data-end="2603">
💡 Founder of <strong data-start="2617" data-end="2629">Multimax</strong> — “Beyond Tech, Beyond Limit.”</p>
<blockquote data-start="2663" data-end="2713">
<p data-start="2665" data-end="2713"><em data-start="2665" data-end="2711">“Every big goal starts with a small To-Do ✅”</em></p>
</blockquote>
<hr data-start="2715" data-end="2718">
<h2 data-start="2720" data-end="2740">📬 <strong data-start="2726" data-end="2740">9. Contact</strong></h2>
<p data-start="2741" data-end="2888">🌐 Website: <a data-start="2753" data-end="2766" class="decorated-link" rel="noopener" href="#">Multimax.com<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a><br data-start="2766" data-end="2769">
📧 Email: <a data-start="2779" data-end="2793" class="decorated-link cursor-pointer" rel="noopener">multimax305@gmail.com<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a><br data-start="2793" data-end="2796">
🐙 GitHub: <a data-start="2807" data-end="2850" rel="noopener" target="_new" class="decorated-link" href="https://github.com/raj-20-del">raj-20-del<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a><br data-start="2850" data-end="2853">
📸 Instagram: <a data-start="2867" data-end="2886" class="decorated-link" rel="noopener" href="#">its.me_ra_s_12<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg width="20" height="20" viewBox="0 0 20 20" fill="currentColor" xmlns="http://www.w3.org/2000/svg" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><path d="M14.3349 13.3301V6.60645L5.47065 15.4707C5.21095 15.7304 4.78895 15.7304 4.52925 15.4707C4.26955 15.211 4.26955 14.789 4.52925 14.5293L13.3935 5.66504H6.66011C6.29284 5.66504 5.99507 5.36727 5.99507 5C5.99507 4.63273 6.29284 4.33496 6.66011 4.33496H14.9999L15.1337 4.34863C15.4369 4.41057 15.665 4.67857 15.665 5V13.3301C15.6649 13.6973 15.3672 13.9951 14.9999 13.9951C14.6327 13.9951 14.335 13.6973 14.3349 13.3301Z"></path></svg></span></a></p>
<hr data-start="2890" data-end="2893">
<h2 data-start="2895" data-end="2919">🏁 <strong data-start="2901" data-end="2919">10. Conclusion</strong></h2>
<p data-start="2920" data-end="3127">The <strong data-start="2924" data-end="2948">Smart To-Do List App</strong> proves that even small projects can teach powerful lessons in web development 💪.<br data-start="3030" data-end="3033">
With simple tech and creative logic, you can build something both <strong data-start="3099" data-end="3123">useful and beautiful</strong> ✨</p>
<!--EndFragment-->
</body>
</html>🧭 Smart To-Do List App — Wiki

Welcome to the official Wiki of the Smart To-Do List App 📝
This document gives a full overview of the project — from concept to features, setup, and usage 🚀

🌟 1. Introduction

The Smart To-Do List App is a simple yet powerful web-based task manager built using HTML, CSS, and JavaScript.
It helps users manage their daily tasks effectively by allowing them to add, edit, delete, and mark tasks as complete ✅.
All data is stored locally using LocalStorage, ensuring tasks remain saved even after page reloads.

🎯 Goal: To build a clean, responsive, and beginner-friendly productivity app.

⚙️ 2. Technologies Used
Tech	Description
🌐 HTML	Provides structure and layout
🎨 CSS	Handles design and styling
⚙️ JavaScript	Manages interactivity and task logic
💾 LocalStorage	Stores data on the browser for persistence
💡 3. Core Features

✅ Add new tasks instantly

🧹 Delete completed or unwanted tasks

🧠 Edit tasks anytime

💾 Automatic save via LocalStorage

📱 Fully responsive for mobile & desktop

🎨 Minimal UI with smooth animations

🚀 4. Installation & Setup

Follow these simple steps to get started:

1️⃣ Clone this repository  
   git clone https://github.com/Raj20-max/todo-list-app.git  

2️⃣ Open the folder  
   cd todo-list-app  

3️⃣ Launch the app  
   Open index.html in your browser  


Boom 💥 your To-Do List is live!

🧩 5. File Structure
📁 To-Do-List-App/
 ┣ 📄 index.html      # Main HTML file
 ┣ 🎨 style.css       # CSS styling
 ┣ ⚙️ script.js       # JS logic for tasks
 ┗ 📁 assets/         # (Optional) icons, images, etc.

🧠 6. How It Works

1️⃣ User adds a task in the input box.
2️⃣ The app dynamically updates the task list using DOM manipulation.
3️⃣ All tasks are stored in LocalStorage (no backend needed).
4️⃣ When the page reloads, tasks auto-load from LocalStorage.

🌈 7. Future Improvements

🚀 Add task categories or priorities
📅 Add due dates or reminders
🌙 Dark mode toggle
🧭 Sync with online storage or account login

❤️ 8. Author & Credits

👨‍💻 Developed by Raj
💡 Founder of [Multimax](https://github.com/Raj20-max/To-Do-List/wiki/_new#) — “Beyond Tech, Beyond Limit.”

“Every big goal starts with a small To-Do ✅”

📬 9. Contact

📧 Email: multimax305@gmail.com

🐙 GitHub: [raj-20-del](https://github.com/raj-20-del)

📸 Instagram: [its.me_ra_s_12](https://github.com/Raj20-max/To-Do-List/wiki/_new#)

🏁 10. Conclusion

The Smart To-Do List App proves that even small projects can teach powerful lessons in web development 💪.
With simple tech and creative logic, you can build something both useful and beautiful ✨