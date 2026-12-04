# مدير · Mudeer

مجموعة قوالب جاهزة لإدارة مشروع تعليمي أو إبداعي صغير: لوحة مهام، وأدوار مراجعة، وقائمة تحقق قبل النشر. تعمل بالنسخ واللصق داخل أي محادثة مجانية، بدون تثبيت ولا مفاتيح ولا حسابات إضافية.

© جمال أيمن · Gamal Ayman — MIT License

## العربية

### ما هذا؟
"مدير" حزمة نصوص (prompts) وقوالب. تلصق `prompts/manager.md` كتعليمات ثابتة لمشروعك في محادثتك المفضلة، فتتحول المحادثة إلى مدير مشروع يحوّل أي طلب إلى لوحة مهام، ويوزعها على أدوار مراجعة، ويقيّم ما تلصقه له من مخرجات.

### ما الذي يفعله؟
- لوحة مهام بأعمدة ثابتة: الرقم، المهمة، الدور المسؤول، المدخلات، معيار القبول، الحالة.
- أدوار فرعية للمراجعة: كلمات، راب، بوب، تجويد، مخارج الحروف، معاني، سجع، وزن، قافية، بناء وتوزيع، واتساق مع الهوية.
- ستة أدوار جاهزة في مجلد `roles/`: مراجع المنهج، مراجع اللغة، مراجع المحتوى الحساس، كاتب السيناريوهات، مصمم الأنشطة، مراجع الخصوصية.
- لجنة استماع للأغاني والتلاوة والأصوات (`roles/listening-panel.md`) بأدوار: الصوتيات واللسانيات، التجويد والقراءات، الإيقاع والعروض، الأداء الصوتي، ناقد الكلمات.
- قائمة تحقق قبل النشر (`templates/pre-publish-checklist.md`).

### التعلم من المراجعات
مجلد `memory/` فيه `lessons-learned.md` و`feedback-log.md`. بعد كل مراجعة يعطيك المدير سطراً جاهزاً للنسخ إليهما، والصق `lessons-learned.md` في بداية الجلسة التالية. النسخ مرقمة في `CHANGELOG.md` والقديمة في `prompts/archive/`. المدير لا يعدّل تعليماته بنفسه: يقترح، وأنت تقرر.

### حدود صريحة
- هو لا يعمل في الخلفية ولا يشغّل وكلاء حقيقيين: "الأدوار" مجرد تعليمات تُطبَّق داخل المحادثة.
- أنت من يلصق اللوحة للمنفذ ويعيد إليه النتائج.
- إن كانت أداتك لا تقرأ الصوت، فلجنة الاستماع تراجع النص فقط. لا تدّعِ أنها استمعت. وأحكام التجويد والقراءات تُراجَع دائماً مع معلم مجاز.
- يتحقق من القواعد التي تكتبها أنت. لا يغني عن مراجعتك للمحتوى الديني أو القانوني أو المنهجي.

### البدء السريع
1. انسخ `templates/project-rules.md` واملأه بقواعد مشروعك (أمثلة في `examples/`).
2. أنشئ مشروعاً أو محادثة جديدة، والصق `prompts/manager.md` ثم قواعدك كتعليمات ثابتة.
3. اكتب: "حوّل هذه الفكرة إلى لوحة مهام" وألصق الفكرة.
4. لمراجعة مخرجات، اكتب: "راجع هذا بدور مراجع المنهج" والصق النص.
5. قبل النشر امرّ على `templates/pre-publish-checklist.md`.

### مبادئ
- لا يُختلق مصدر ولا رقم درس: ما لم يُتأكد منه يُكتب "يحتاج تأكيد".
- لا يُنشر شيء قبل موافقة صاحب المشروع.
- لا بيانات شخصية ولا مفاتيح في هذا المستودع ولا في قواعدك.

## English

### What it is
Mudeer is a pack of copy-paste prompts and templates to run a small educational or creative project: a task board, review roles, and a pre-publish checklist. It works in any free chat assistant. No install, no keys, no extra accounts.

### What it does
- A fixed task board: number, task, responsible role, inputs, acceptance test, status.
- Sub-reviewers: lyrics, rap, pop, tajweed, makharij al-huruf, meanings, saj', wazn/meter, qafiya, structure & arrangement, persona continuity.
- Six ready roles in `roles/`: curriculum checker, language checker, sensitive-content checker, script writer, activity designer, privacy checker.
- A listening panel for songs, recitation and voices (`roles/listening-panel.md`) with roles: phonetics & linguistics, tajweed & qira'at, rhythm & prosody, vocal reviewer, lyric critic.
- A pre-publish checklist (`templates/pre-publish-checklist.md`).

### Learning from reviews
`memory/` holds `lessons-learned.md` and `feedback-log.md`. After each review the manager gives you a copy-ready line for each; paste `lessons-learned.md` at the start of the next session. Versions are numbered in `CHANGELOG.md`, old ones in `prompts/archive/`. The manager never rewrites its own instructions: it proposes, you decide.

### Honest limits
- It does not run in the background or start real agents. Roles are instructions applied inside one chat.
- You carry the board to whoever builds, and bring results back.
- If your assistant cannot read audio, the listening panel reviews text only. It must say so. Tajweed and qira'at notes always go to a qualified teacher for the final word.
- It checks the rules you write. It does not replace your own review of religious, legal or curriculum content.

### Quick start
1. Copy `templates/project-rules.md` and fill in your project rules (see `examples/`).
2. Open a new project or chat, and paste `prompts/manager.md` plus your rules as standing instructions.
3. Say: "Turn this idea into a task board", then paste the idea.
4. To review output: "Review this as the curriculum checker", then paste the text.
5. Before publishing, go through `templates/pre-publish-checklist.md`.

### Principles
- Never invent a source or a lesson number. Unverified items are marked "needs confirmation".
- Nothing is published before the owner agrees.
- No personal data or keys in this repo or in your rules.
