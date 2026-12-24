# VibeCoding

مستودع موحّد لإدارة **قواعد وكلاء البرمجة (`AGENTS.md`)** ومجموعة من **المهارات القابلة لإعادة الاستخدام (`skills/`)** لتوجيه وكلاء الذكاء الاصطناعي مثل **Claude Code** و**OpenCode** بأسلوب عملي وموحّد عبر جميع المشاريع.

بدل تكرار نفس التعليمات والـ workflows في كل أداة أو كل مشروع جديد، يجمع هذا المستودع:

- **`AGENTS.md`**: المصدر الأساسي لقواعد العمل الهندسية، وإدارة سيرفرات MCP عبر `mcpc`، ومعايير التحقق، وأدوات استكشاف الكود (`CodeGraph`).
- **`skills/`**: مكتبة مهارات متخصصة في إعادة الهيكلة، وتدقيق الكود، وتوليد `AGENTS.md`، وأطر التفكير التحليلي، وتحسين الكتابة، والتعلّم النشط.

---

## تثبيت المهارات (Skills)

### Via npx

```bash
npx skills add OfficialMoAdel/VibeCoding
```

### Skills

| Skill | Description |
| :--- | :--- |
| [code-refactorer](skills/code-refactorer/SKILL.md) | إعادة هيكلة الكود العامل إلى معمارية طبقية نظيفة ومبادئ SOLID مع الحفاظ التام على نفس السلوك. |
| [first-principles-thinking](skills/first-principles-thinking/SKILL.md) | تفكيك المشكلات العالقة أو القرارات المكلفة إلى حقائق مؤكدة، وإسقاط الافتراضات الموروثة، وإعادة بناء الحل من الصفر مع اختبار رخيص قبل الالتزام. |
| [generate-agents-md](skills/generate-agents-md/SKILL.md) | تحليل المستودع وتوليد هيكل `AGENTS.md` خفيف وهرمي (`nearest-wins`) باستخدام فهرسة JIT وأوامر موثّقة من إعدادات المشروع. |
| [humanizer](skills/humanizer/SKILL.md) | اكتشاف وإزالة أنماط الكتابة المولّدة بالذكاء الاصطناعي لجعل النص طبيعياً وأقرب للصوت البشري مع الحفاظ على المعنى. |
| [internals](skills/internals/SKILL.md) | تدقيق معماري وأمني عميق متعدد المراحل يقارن مشروعك بأنماط الإنتاج المستخلصة من معمارية Claude Code. |
| [pre-mortem](skills/pre-mortem/SKILL.md) | افتراض فشل الخطة أو الإطلاق بعد 6 أشهر والعمل عكسياً لكشف النقاط العمياء وتحصين الخطة قبل التنفيذ. |
| [product-deslop](skills/product-deslop/SKILL.md) | تدقيق مستقل للمشروع والكود من المبادئ الأولى لإزالة التعقيد الزائد (`AI slop`) والديون التقنية والميزات غير المكتملة مع خارطة `P0–P3`. |
| [second-order-thinking](skills/second-order-thinking/SKILL.md) | تتبّع التبعات من الدرجة الثانية والثالثة والآثار الجانبية وردود فعل الآخرين للقرارات الكبيرة أو التنافسية وإعادة تصميم البديل الأفضل. |
| [socratic-learning-loop](skills/socratic-learning-loop/SKILL.md) | معلّم سقراطي وحلقة تدريب يومية تعتمد على التلميحات والاختبارات وخرائط إتقان `0–5` و`Teach Back` و`Role-Play` بدل الإجابات المباشرة. |
| [structured-problem-solving](skills/structured-problem-solving/SKILL.md) | تفكيك المشكلات الغامضة بشجرة `MECE` والفرضيات وأولوية `80/20` وصياغة توصيات تنفيذية بأسلوب `SCQA` ومبدأ الهرم. |
| [systems-thinking](skills/systems-thinking/SKILL.md) | تشخيص المشكلات المتكررة في الحياة والعمل والمال والعادات برسم بنية النظام والمصائد واقتراح نقطة رافعة هيكلية بدل نصائح الإرادة. |
| [systems-thinking-ops](skills/systems-thinking-ops/SKILL.md) | تشخيص الأعطال المتكررة وعنق الزجاجة والديون التشغيلية في بيئات الهندسة والـ DevOps والـ SysAdmin واقتراح حلول هيكلية وأتمتة. |

---

## هيكل المستودع

```text
VibeCoding/
├── AGENTS.md                        # القواعد الأساسية الموحّدة للوكلاء (Global Rules)
├── README.md
└── skills/
    ├── code-refactorer/             # إعادة هيكلة الكود وفق الطبقات وSOLID
    ├── first-principles-thinking/   # التفكير من المبادئ الأولى
    ├── generate-agents-md/          # توليد هيكل AGENTS.md للمشاريع القائمة
    ├── humanizer/                   # تنقية النصوص من أنماط AI (+ references/patterns.md)
    ├── internals/                   # تدقيق عميق مقابل أنماط إنتاج Claude Code
    ├── pre-mortem/                  # تحليل الفشل الاستباقي للخطط والقرارات
    ├── product-deslop/              # تنظيف المشاريع من AI slop وبناء خارطة P0–P3
    ├── second-order-thinking/       # التفكير من الدرجة الثانية والثالثة
    ├── socratic-learning-loop/      # المعلّم السقراطي وحلقة التعلّم النشط
    ├── structured-problem-solving/  # تفكيك المشكلات بشجرة MECE ومذكرات SCQA
    ├── systems-thinking/            # التفكير المنظومي للمشكلات المتكررة
    └── systems-thinking-ops/        # التفكير المنظومي للعمليات والبنية التحتية
```

---

## ماذا يحتوي `AGENTS.md`؟

يمثّل `AGENTS.md` مصدر الحقيقة الوحيد للقواعد العامة التي تُنشر إلى OpenCode وClaude Code، ويشمل:

- **بوابة MCP موحّدة (`mcpc`):** توجيه كل استدعاءات سيرفرات MCP عبر `mcpc` مع فحص الـ schemas قبل التنفيذ.
- **معايير الهندسة والتحرير:** معالجة السبب الجذري لا الأعراض، تعديلات جراحية محدودة النطاق، ومنع القيم الافتراضية الصامتة أو التجريدات غير المطلوبة.
- **التحقق قبل الإغلاق (`Verification` & `Definition of Done`):** عدم إعلان الإنجاز بدون دليل وتشغيل أضيق اختبار مناسب أولاً ثم الفحوصات الأوسع.
- **تصفح الكود عبر `CodeGraph`:** استخدام `codegraph` قبل البحث اليدوي في المستودعات المفهرسة (التي تحتوي على `.codegraph/`).

> لتوليد ملفات `AGENTS.md` هرمية مخصّصة لأي مشروع قائم، استدعِ المهارة [`generate-agents-md`](skills/generate-agents-md/SKILL.md) بدلاً من كتابتها يدوياً.

---

## نشر `AGENTS.md` للأدوات المحلية

الهدف هو الاحتفاظ بنسخة واحدة في المستودع (`AGENTS.md`) ونشرها في المسار المناسب لكل أداة:

| الأداة | Windows | Linux / macOS |
| :--- | :--- | :--- |
| **OpenCode** | `C:\Users\<username>\.config\opencode\AGENTS.md` | `~/.config/opencode/AGENTS.md` |
| **Claude Code** | `C:\Users\<username>\.claude\CLAUDE.md` | `~/.claude/CLAUDE.md` |

### لماذا يتغيّر الاسم في Claude Code؟

- **Claude Code** يقرأ التعليمات العامة للمستخدم من `CLAUDE.md` في كل جلسة ولا يقرأ `AGENTS.md` مباشرة كملف أساسي.
- **OpenCode** يعتمد على `AGENTS.md` كملف قواعد عالمي، ويستخدم `CLAUDE.md` كـ fallback فقط إذا لم يجد `AGENTS.md`.

### نسخ سريع

#### Linux / macOS
```bash
cp AGENTS.md ~/.config/opencode/AGENTS.md
cp AGENTS.md ~/.claude/CLAUDE.md
```

#### Windows PowerShell
```powershell
Copy-Item ".\AGENTS.md" "$HOME\.config\opencode\AGENTS.md" -Force
Copy-Item ".\AGENTS.md" "$HOME\.claude\CLAUDE.md" -Force
```

---

## داخل المشروع: استخدام Symbolic Link

إذا أردت استخدام نفس الملف داخل مشروع واحد مع OpenCode وClaude Code بدون تكرار المحتوى، اجعل `CLAUDE.md` رابطاً رمزياً يشير إلى `AGENTS.md` حتى ينعكس أي تعديل تلقائياً:

#### Linux / macOS
```bash
ln -s AGENTS.md CLAUDE.md
```

#### Windows PowerShell
```powershell
New-Item -ItemType SymbolicLink -Path .\CLAUDE.md -Target .\AGENTS.md
```

#### Windows CMD
```cmd
mklink CLAUDE.md AGENTS.md
```

> ملاحظة: إذا كان `CLAUDE.md` موجوداً بالفعل، احذفه أولاً قبل إنشاء الـ symbolic link.

---

## ملاحظات مهمة

- إذا كنت تستخدم OpenCode وClaude Code معاً، يعطي OpenCode أولوية لـ `~/.config/opencode/AGENTS.md` على `~/.claude/CLAUDE.md` عند وجود الاثنين.
- حافظ على `AGENTS.md` / `CLAUDE.md` مختصراً ومركزاً؛ الملفات الطويلة تستهلك سياقاً أكبر وتقلّل التزام الوكيل بالقواعد.
