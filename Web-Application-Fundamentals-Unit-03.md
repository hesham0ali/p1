# الوحدة التالتة — مسؤوليات المتصفح (Browser Responsibilities)

> الكورس: Web Application Fundamentals  
> التطبيق: Acme Shop  
> الفكرة: أفهم المتصفح كـ execution environment، مش مجرد برنامج بيعرض مواقع.

## 1. أنا ليه محتاج أفهم المتصفح كبنتستر؟

في الوحدة الأولى فهمت مكونات التطبيق والـ Trust Boundaries، وفي التانية فهمت الرسائل اللي بتتنقل بين الـ Client والـ Server. هنا بقى هفهم إيه اللي بيحصل للرسالة بعد ما توصل للمتصفح، وإزاي الكود بيتنفذ، وإيه اللي المتصفح بيسمحله يعمله وإيه اللي بيمنعه.

فيه فرق كبير بين البيانات اللي السيرفر بعتهالي، والبيانات اللي JavaScript قرأتها، والحاجة اللي ظهرت قدامي على الشاشة. لو تعاملت مع التلاتة على إنهم نفس الحاجة، هفهم سلوك التطبيق غلط.

من منظور الهجوم، أنا بدور على مكان البيانات بتتحول فيه من مجرد input لحاجة المتصفح بيفسرها وينفذها، وعلى المكان اللي التطبيق بيثق فيه في قرار اتاخد عند الـ Client، وعلى الحدود اللي بتمنع كود موقع من الوصول لبيانات موقع تاني.

مش كل حاجة أقدر أغيرها في المتصفح تعتبر vulnerability. لو غيرت السعر في Elements وشوفته اتغير على شاشتي، ده مش معناه إن السيرفر وافق يبيعلي بالسعر الجديد. لازم أثبت أثر على حاجة أمنية أو على الـ trusted state.

---

## 2. الملف اللي وصل مش هو الصفحة اللي شايفها

لما أطلب الصفحة الأساسية من Acme Shop:

```bash
curl -s http://localhost:8000/
```

هلاقي HTML بسيط فيه حاجة شبه دي (مقتطف من الدرس):

```html
<link rel="stylesheet" href="style.css">
<main>
  <h1>Acme Shop</h1>
  <input id="search" type="search" placeholder="Search products">
  <p>Cart: <span id="cart-count">0</span></p>
  <div id="products"></div>
</main>
<script src="app.js"></script>
```

الـ products container فاضي. لكن لو فتحت نفس الصفحة في المتصفح هشوف المنتجات وأسعارها. مش تناقض: curl جابلي الـ response body، أما المتصفح قرأ الـ HTML وحمّل ملفات تانية ونفذ JavaScript وجاب بيانات المنتجات وعرضها.

```mermaid
flowchart TD
 A[HTML response] --> B[HTML parser]
 B --> C[DOM]
 A --> D[Load CSS and JavaScript]
 D --> E[JavaScript fetches product JSON]
 E --> F[Render products]
 F --> C
 C --> G[Visible page]
```

### الزاوية الأمنية

لو أنا بعمل mapping لتطبيق، قراءة الـ HTML لوحدها مش كفاية. ممكن الـ endpoints أو طريقة إرسال البيانات أو الـ event handlers تكون موجودة في ملفات JavaScript. وفي المقابل، مش كل حاجة موجودة في الكود معناها إن الـ endpoint شغال أو إن الوصول ليه مسموح. الكود بيديني فرضية، والـ HTTP traffic بيديني دليل على السلوك الفعلي.

---

## 3. فهم الـ DOM

الـ DOM اختصار Document Object Model. المتصفح بيعمل parsing للـ HTML ويبني منه tree من الـ objects في الذاكرة. كل element ليه properties وعلاقات مع الـ parent والـ children.

مثال بسيط:

```text
Document
└── html
    ├── head
    └── body
        └── main
            ├── h1
            ├── input#search
            ├── p
            │   └── span#cart-count
            └── div#products
```

الـ DOM مش نسخة نصية من الملف الأصلي. ده model حي، أقدر أضيفله عناصر وأحذف منه وأغيره عن طريق JavaScript، من غير ما يتغير الـ HTML اللي موجود على السيرفر.

```javascript
const title = document.querySelector('h1');
title.textContent = 'Local test';
```

التغيير ده هيظهر عندي بس. مش بيبعت request لوحده، ومش بيغير ملف السيرفر أو بيانات قاعدة البيانات.

### الفرق بين الـ Source والـ DOM

| الأداة | بتوريني إيه؟ |
|---|---|
| View Page Source | مصدر الـ HTML قبل تعديلات JavaScript، مش الـ DOM الحالي |
| Network → Response | محتوى رد معين استقبله المتصفح |
| Elements | الـ DOM الحالي بعد الـ parsing والتعديلات |
| Sources | ملفات الكود اللي المتصفح حمّلها |
| Console | بيئة تنفيذ JavaScript ومتابعة الـ errors |

لو عايز أعرف السيرفر رجع إيه في الطلب ده، أرجع للـ Network مش Elements. ولو عايز أعرف البيانات بقت إيه بعد تنفيذ الكود، أبص على Elements والـ Console.

الـ View Source مش بالضرورة دليل مطابق لطلب قديم؛ ممكن ظروف التحميل أو الـ session تختلف. الـ Network Response للطلب نفسه أدق في الحالة دي.

---

## 4. فهم الـ CSSOM والـ Rendering

الـ CSSOM اختصار CSS Object Model. زي ما المتصفح بيحوّل الـ HTML لشجرة DOM، بيحلل قواعد CSS ويبني representation يقدر يستخدمه لحساب الـ styles.

بشكل مبسط، المتصفح بيجمع معلومات الـ DOM والـ CSS، يحدد العناصر اللي هتدخل في عملية الرسم، يحسب أماكنها وأحجامها (Layout)، وبعدين يرسمها (Paint)، وممكن يعمل Compositing للطبقات.

```mermaid
flowchart LR
 A[HTML] --> B[DOM]
 C[CSS] --> D[CSSOM]
 B --> E[Render tree]
 D --> E
 E --> F[Layout]
 F --> G[Paint]
 G --> H[Compositing]
```

مش محتاج أحفظ تفاصيل الـ rendering engine دلوقتي، المهم أفهم الفرق بين وجود عنصر في الذاكرة وظهوره على الشاشة.

```css
.admin-panel {
  display: none;
}
```

الـ display: none بيمنع العنصر من المشاركة في الـ layout المعتاد، لكن مش بيحذفه من الـ DOM. لو بياناته اتحملت بالفعل، ممكن JavaScript أو Elements يقرأها.

### الزاوية الأمنية

إخفاء زرار أو بيانات باستخدام CSS مش authorization. ولو التطبيق بيبعت بيانات حساسة لحساب مش مسموحله يشوفها، مجرد إخفائها من الواجهة مش حماية.

في نفس الوقت، وجود زرار Admin مخفي مش دليل كافي على Broken Access Control. السؤال هو: هل الـ server بيرفض العملية لو الحساب غير مصرحله؟ لازم أختبر القرار على الـ backend باستخدام حسابات اللاب المصرح بيها.

---

## 5. إزاي JavaScript بيبني عناصر الصفحة؟

في `frontend/app.js` فيه function بتاخد المنتجات وتعرضها. الجزء ده من الدرس:

```javascript
function renderProducts(products) {
  list.innerHTML = "";
  products.forEach((product) => {
    const card = document.createElement("div");
    card.className = "product";

    const title = document.createElement("h2");
    title.textContent = product.name;

    // price and button are created elsewhere in this function
    card.append(title, price, button);
    list.appendChild(card);
  });
}
```

ده مقتطف توضيحي، مش function كاملة مستقلة؛ تعريف `price` و`button` مش ظاهر في الصورة.

- الـ `createElement` بيعمل DOM object جديد، لسه مش موجود داخل شجرة الصفحة.
- الـ `textContent` بيحط قيمة نصية جوه العنصر.
- الـ `append` و`appendChild` بيربطوا العناصر ببعض ويدخلوها في الشجرة.
- السطر `list.innerHTML = ""` بيفضي النتائج القديمة قبل بناء النتائج الجديدة.

بالتالي الـ backend مش لازم يرجع HTML لكل منتج. ممكن يرجع JSON، والمتصفح هو اللي يحول الـ JSON ده لعناصر فعلية.

### أهم سؤال بالنسبة لي

البيانات اللي جاية من الـ API دي بتدخل أنهي DOM API؟ وهل الـ API دي بتتعامل مع البيانات كنص ولا markup؟ الفرق ده هو أساس جزء كبير من الـ Client-side Security.

---

## 6. الفرق بين textContent وinnerHTML

الاتنين ممكن يغيروا محتوى element، لكن طريقة تفسير القيمة مختلفة.

```javascript
const value = '<b>Hello</b>';
const node = document.createElement('div');
node.textContent = value;
console.log(node.textContent);
console.log(node.children.length); // 0

node.innerHTML = value;
console.log(node.children.length); // 1
```

مع `textContent`، العلامات بتفضل نص عادي. مع `innerHTML`، المتصفح بيعمل parsing للقيمة كـ HTML وبيحول الـ b لعنصر حقيقي.

التجربة دي أقدر أعملها في Console داخل اللاب من غير ما ألمس بيانات مستخدمين أو أشغل كود هجومي.

### علاقتها بالـ XSS

هنا لازم أفهم تلات مصطلحات:

- الـ Source: المكان اللي البيانات بتدخل منه، زي URL أو API response أو input.
- الـ Sink: المكان اللي الكود بيستخدم فيه البيانات، زي `innerHTML`.
- الـ Data Flow: رحلة القيمة من الـ source للـ sink، بما فيها أي transformations أو sanitization.

```mermaid
flowchart LR
 A[Untrusted input] --> B[Application JavaScript]
 B --> C[DOM sink]
 C --> D[Browser interpretation]
```

لو القيمة غير الموثوقة وصلت لـ HTML sink من غير معالجة مناسبة للسياق، ممكن يحصل HTML Injection، وفي ظروف معينة يوصل لـ XSS. مش أي استخدام لـ innerHTML ثغرة، ومش كل HTML Injection معناها تنفيذ JavaScript. كمان script elements اللي بتتضاف عن طريق innerHTML مش بتتنفذ تلقائيا بالطريقة المعتادة، لكن ده مش بيخلي الـ sink آمن.

في Acme Shop اسم المنتج بيتحط باستخدام `textContent`، وده اختيار مناسب للسياق النصي. أما تفريغ الـ list باستخدام `innerHTML = ""` فالقيمة ثابتة ومفيهاش user input، وبالتالي مش finding لوحدها.

الـ `textContent` آمن لعرض النص في السياق العادي ده، لكن مش حل شامل لأي سياق تاني زي URL أو JavaScript أو attributes.

---

## 7. توقيت تنفيذ الـ Script

في التطبيق الـ script موجود في آخر الـ body:

```html
<div id="products"></div>
<script src="app.js"></script>
```

وده مهم لأن أول سطور الكود بتعمل lookup لعناصر موجودة في الصفحة:

```javascript
const list = document.querySelector("#products");
const search = document.querySelector("#search");
const cartCount = document.querySelector("#cart-count");
```

الـ querySelector بيرجع أول element مطابق، أو null لو العنصر مش موجود وقت التنفيذ. هو بيدور في الـ DOM الحالي مش في النص الأصلي للملف.

لو script عادي اتنفذ قبل بناء العنصر، ممكن المتغير يرجع null. ولو الكود حاول يستخدم property عليه هلاقي TypeError.

### توسع للمذاكرة: async وdefer

الـ classic script من غير attributes غالبا بيوقف الـ HTML parsing لحد ما يتنفذ. الـ defer بيخلي تحميله يحصل بالتوازي والتنفيذ بعد انتهاء parsing وقبل DOMContentLoaded. الـ async بيتنفذ لما يبقى جاهز، ومش مضمون إن ترتيب التنفيذ يطابق ترتيب الـ scripts في الصفحة.

لما أشوف JS error، مش لازم أفترض إنها vulnerability. ممكن تكون مشكلة execution timing أو selector غلط. أبص على stack trace وأحدد العنصر والقيمة ووقت التنفيذ، وبعدها أشوف هل فيه security impact ولا مجرد bug.

---

## 8. فهم الـ Events والـ Event Delegation

المتصفح مش بيشغل الكود مرة واحدة وخلاص. بعد تشغيل الصفحة، الكود ممكن يستنى events زي click وinput ويرد عليها.

الـ event object بيحتوي معلومات عن اللي حصل، ومن أهمها `target`، اللي بيمثل العنصر اللي بدأ منه الحدث، و`currentTarget`، اللي بيمثل العنصر المسجل عليه الـ listener أثناء تنفيذه.

الـ event propagation غالبا بتعدي بمراحل capturing ثم target ثم bubbling بالنسبة للأحداث اللي بتدعم bubbling.

```mermaid
flowchart TD
 A[Document] --> B[Products container]
 B --> C[Product card]
 C --> D[Add button]
 D -. Bubbling .-> C
 C -. Bubbling .-> B
 B -. Bubbling .-> A
```

في Acme Shop الكود بيستخدم listener واحد على الـ parent:

```javascript
list.addEventListener("click", (event) => {
  if (event.target.matches(".add")) {
    cart += 1;
    cartCount.textContent = cart;
  }
});
```

ده اسمه Event Delegation. بدل ما أسجل listener على كل زرار بعد كل render، بسجل listener على parent ثابت. لما click يحصل على زرار جديد، الحدث بيطلع للـ parent والكود يحدد هل الـ target مطابق ولا لأ.

ملاحظة: لو الزرار جواه icon أو span، الـ target ممكن يكون العنصر الداخلي، وساعتها matches على الزرار نفسه ممكن تفشل. استخدام closest مع التحقق من حدود الـ parent حل شائع للمشكلة دي. ده توسع هندسي، مش تغيير موجود في كود الدرس.

### الزاوية الهجومية: مين صاحب القرار؟

الـ cart هنا مجرد متغير `let cart = 0` عايش في JavaScript memory. لما أدوس Add، العدد بيتغير محليا ومفيش request في الـ handler المعروض. يعني اللي حاصل UI state مش عملية شراء مسجلة عند السيرفر.

لو التطبيق الحقيقي بيستخدم القيمة المحلية دي كدليل نهائي على عدد المنتجات أو السعر أو الصلاحيات، ساعتها عندي فرضية إن فيه client-side trust issue. لكن لازم أتابع العملية لحد الـ server وأثبت إن القرار النهائي اتأثر فعلا.

---

## 9. الفرق بين Navigation وfetch

الـ navigation التقليدي لصفحة جديدة عادة بيحمل HTML document جديد، والمتصفح يبني DOM جديد ويشغل الكود من جديد. لو عداد السلة محفوظ بس في متغير JavaScript، إعادة تحميل الصفحة غالبا ترجعه لحالته الأولية.

أما `fetch` فبيسمح للـ JavaScript يبعت request وهو لسه شغال في نفس الـ document. لما الرد يرجع، الكود يقدر يعدل جزء من الـ DOM من غير navigation كامل.

مش أي تغيير في URL معناه document جديد؛ تغيير الـ fragment أو استخدام History API ممكن يغير العنوان من غير تحميل document جديد.

### مثال البحث في Acme Shop

```javascript
function loadProducts(term) {
  const url = term
    ? "/api/products?q=" + encodeURIComponent(term)
    : "/api/products";

  fetch(url)
    .then((response) => {
      if (!response.ok) {
        throw new Error("HTTP " + response.status);
      }
      return response.json();
    })
    .then(renderProducts)
    .catch((error) => console.error(error));
}

search.addEventListener("input", () => loadProducts(search.value.trim()));
```

الرحلة بالتفصيل:

1. المستخدم بيكتب في search input.
2. المتصفح بيطلق input event.
3. الكود بياخد القيمة الحالية ويشيل المسافات من الطرفين بـ trim.
4. الـ encodeURIComponent بيعمل encoding للقيمة عشان تفضل جزء من query parameter واحد.
5. الـ fetch بيبعت HTTP request ويرجع Promise.
6. لما الـ response يبقى متاح، الـ handler يراجع status.
7. الـ response.json بتقرأ الـ body وتفسرها كـ JSON بشكل asynchronous.
8. الـ renderProducts بتاخد البيانات وتحدث الـ DOM.

الـ Promise مش response نفسها. هي object بيمثل نتيجة عملية ممكن تخلص بعدين أو تفشل. وده بيسمح للمتصفح يكمل التعامل مع الواجهة بدل ما يستنى الشبكة بشكل blocking.

```mermaid
sequenceDiagram
 participant U as User
 participant J as JavaScript
 participant S as Server
 participant D as DOM
 U->>J: input event
 J->>S: GET /api/products?q=cable
 S-->>J: JSON response
 J->>J: Check status and parse JSON
 J->>D: renderProducts
 D-->>U: Updated products
```

### الـ encoding مش validation

الـ encodeURIComponent هدفه يحافظ على حدود قيمة الـ query parameter وقت بناء URL. مثلا لو المستخدم كتب `a&b` هتبقى `a%26b`، فمش هتتحول بالخطأ لفاصل بين parameters.

لكن ده مش معناه إن البيانات آمنة بالنسبة للـ SQL أو HTML أو business logic. السيرفر ممكن يفك الـ encoding ويرجع للقيمة الأصلية. كل سياق محتاج طريقة معالجة مناسبة ليه.

---

## 10. فهم الـ Network والـ Initiator

لو فتحت DevTools على Acme Shop واخترت Network ثم Fetch/XHR وكتبت في البحث، هقدر أشوف الـ requests اللي بتطلع من الصفحة.

أراجع الحاجات دي:

- الـ Request URL والـ method والـ query parameters.
- الـ Status Code والـ Response Headers والـ JSON body.
- الـ Initiator عشان أعرف الكود اللي بدأ منه الطلب.
- الـ Timing عشان أعرف وقت إرسال الطلب ووصول الرد.

في الدرس الـ input listener بيشغل البحث مع كل تغيير في القيمة، فممكن وأنا بكتب `cable` بسرعة أطلع كذا request قبل ما الطلب الأول يخلص.

### مشكلة ترتيب الردود

مش شرط الـ requests ترجع بنفس ترتيب إرسالها. ممكن request لكلمة `ca` يتأخر، وrequest لكلمة `cable` يرجع قبله، وبعدها الرد القديم يوصل ويستبدل النتائج الجديدة.

دي asynchronous response ordering problem. أقدر أثبتها داخل اللاب من الـ Network والـ UI، لكن مش لازم تكون vulnerability. الـ security impact بيعتمد على طبيعة القرار أو البيانات اللي اتأثرت.

من الحلول الهندسية: debounce لتقليل الطلبات، أو AbortController لإلغاء الطلب القديم، أو request sequence للتحقق إن الرد تابع لأحدث طلب قبل عرضه. الـ debounce لوحده مش ضمان إن الردود مش هتتداخل.

---

## 11. الفرق بين fetch failure وHTTP error

دي نقطة مهمة جدا في التشخيص: الـ fetch ممكن ترجع Response حتى لو السيرفر رجع 404 أو 500. وصول HTTP response معناه إن فيه رد وصل، مش إن العملية نجحت.

```javascript
fetch('/api/products')
  .then(response => {
    console.log(response.status, response.ok);
  })
  .catch(error => console.log(error));
```

الـ response.ok بتكون true للـ status من 200 لحد 299. مش بتراجع منطق العملية أو محتوى الـ JSON.

الـ Promise rejection ممكن يحصل بسبب network failure أو CORS block أو cancellation. ولو استخدمت response.json والرد مش JSON صالح، الـ parsing نفسه ممكن يفشل حتى لو status كان 200.

| الحالة | التفسير |
|---|---|
| HTTP 200 وJSON صالح | الرد وصل واتقرأ، لكن لازم أراجع معنى البيانات |
| HTTP 404 أو 500 | الرد وصل، والـ fetch نفسها مش لازم ترفض |
| Network failure | ممكن الـ fetch ترفض من غير Response متاح للكود |
| CORS block | ممكن السيرفر يكون رد لكن المتصفح منع JavaScript من قراءة الرد |
| JSON parsing error | الرد وصل لكن تفسير المحتوى كـ JSON فشل |

لما ألاقي error في Console، أرجع للـ Network قبل ما أحكم هل المشكلة من الـ backend ولا browser policy ولا parsing. رسالة TypeError لوحدها مش دليل كافي على إن السيرفر واقع.

---

## 12. الـ Origin — وحدة العزل في المتصفح

المتصفح مش بيتعامل مع كل المواقع باعتبارها بيئة واحدة. كل صفحة ليها security context، ومن أهم الحاجات اللي بتحدد الحدود دي الـ Origin.

الـ Origin العادي بيتكون من تلات أجزاء: Scheme + Host + Port. الـ path والـ query مش جزء منه.

| العنوان مقارنة بـ `https://acme.com` | النتيجة |
|---|---|
| `https://acme.com/products` | Same-origin |
| `https://acme.com:443` | Same-origin (default port) |
| `http://acme.com` | Cross-origin |
| `https://api.acme.com` | Cross-origin |
| `https://acme.com:8443` | Cross-origin |

ممكن أختبر الفكرة من Console داخل اللاب:

```javascript
location.origin
new URL('https://acme.com/products?q=cable').origin
```

لازم أفرق بين origin وsite. اتنين subdomains ممكن يكونوا same-site لكن cross-origin. الفرق ده هيبقى مهم جدا لما أدرس Cookies وSameSite وCSRF.

## 13. الـ Same-Origin Policy (SOP)

لو أنا فاتح موقع البنك في tab وموقع تاني في tab، الطبيعي إن JavaScript بتاع الموقع التاني ميقدرش يقرأ بيانات البنك لمجرد إن الاتنين مفتوحين في نفس المتصفح. الـ SOP هي واحدة من أهم القواعد اللي بتفرض العزل ده.

اللي لازم أثبته في دماغي إن **إرسال الطلب وقراءة الرد عمليتين مختلفتين**. المتصفح ممكن يسمح بطلب cross-origin في ظروف معينة، لكن يمنع JavaScript من قراءة الرد. وفي حالات تانية ممكن يمنع الطلب الفعلي قبل إرساله لو الـ preflight فشل.

```mermaid
flowchart LR
    A[Page A] --> B[Browser]
    B -->|Cross-origin request if permitted| C[Server B]
    C -->|HTTP response| B
    B --> D{Can script read response?}
    D -->|Allowed| A
    D -->|Blocked| E[CORS error]
```

من منظور أمني، الـ SOP مش authorization على السيرفر. هي حماية بيطبقها المتصفح. عشان كده مينفعش السيرفر يعتمد عليها باعتبارها بديل للتحقق من الهوية والصلاحيات.

كمان منع قراءة الرد مش ضمان إن العملية نفسها ما حصلتش. دي من أهم الأفكار اللي هحتاجها في CSRF: ممكن عملية تغير state تحصل من غير ما الصفحة اللي بدأت الطلب تقدر تقرأ نتيجته، حسب طريقة الطلب وسياسة الـ cookies وحماية السيرفر.

## 14. فتح الصفحة من الديسك بدل السيرفر

لو فتحت `acme-shop/frontend/index.html` مباشرة، العنوان بيبدأ بـ `file://` بدل HTTP. ممكن الـ HTML والـ CSS يظهروا لكن البحث أو تحميل المنتجات يفشل.

السبب مش بالضرورة إن الـ Backend واقع. الـ relative URL زي `/api/products` بيتفسر حسب عنوان الصفحة، والملفات المحلية غالبا بتتعامل كـ opaque origin وبتظهر في سياقات معينة بقيمة `null`.

التجربة اللي أعملها: أقارن فتح الملف مباشرة بفتح `http://localhost:8000/` وأراجع Console وNetwork. لو مفيش HTTP request أصلا، مش هقول إن السيرفر رفضه. ولو فيه CORS error، هراجع العنوان والـ origin والـ response قبل ما أحدد السبب.

القيمة `null` مش اسم موقع موثوق؛ أكتر من security context ممكن ينتجها. السماح بيها بشكل واسع في CORS محتاج مبرر واضح.

## 15. الـ CORS — السماح المنظم بقراءة رد من Origin تاني

الـ CORS اختصار Cross-Origin Resource Sharing. هو protocol بيستخدم HTTP headers عشان السيرفر يعلن للمتصفح إيه الـ origins اللي مسموح للكود بتاعها يقرأ الردود.

مثال توضيحي لرد يسمح لواجهة محلية بالقراءة:

```http
Access-Control-Allow-Origin: http://localhost:8000
```

الـ Origin header اللي في الطلب بيحدد الـ origin اللي بدأ منه الطلب في سياق المتصفح. أما `Access-Control-Allow-Origin` في الرد فهو تصريح السماح. الاتنين مش authentication.

أقدر أراجع الـ headers من غير ما أعرض الـ body:

```bash
curl -s -D - -o /dev/null -H 'Origin: http://localhost:8000' https://httpbin.org/get
```

ده مثال الكورس لخدمة اختبار HTTP عامة، ومش ضمان إن إعداداتها هتفضل ثابتة. الـ curl هنا بيعرض الرد، لكن مش بيحاكي enforcement المتصفح.

### الـ Wildcard والـ Credentials

```http
Access-Control-Allow-Origin: *
```

ده ممكن يكون طبيعي جدا في API بياناتها عامة. مجرد وجود النجمة مش ثغرة. إنما لو الطلب credentials mode بتاعه `include`، المتصفح مش هيتيح قراءة الرد باستخدام wildcard. السماح بالقراءة في الحالة دي بيحتاج origin محدد و:

```http
Access-Control-Allow-Credentials: true
```

حتى مع وجود الـ headers دي، إرسال cookies فعليا بيعتمد على Domain وPath وSecure وSameSite وسياسات المتصفح. الـ CORS مش بيتجاوز القواعد دي.

### أنا كبنتستر بدور على إيه؟

أنا مهتم أعرف مين المفروض يكون عنده حق قراءة بيانات المستخدم، وهل سياسة الـ CORS بتطبق الحدود دي فعلا. لو لقيت السيرفر بيسمح بـ origin غير متوقع، ده observation محتاج اختبار مش finding جاهزة. لازم أثبت داخل بيئة مصرح بيها إن JavaScript من origin غير موثوق يقدر يقرأ بيانات المفروض تكون خاصة، وفي ظروف واقعية للمستخدم. من غير أثر واضح ممكن تكون السياسة متساهلة بس مش قابلة للاستغلال في السياق ده.

## 16. الـ Preflight Request

في طلبات cross-origin معينة، المتصفح بيبعت OPTIONS قبل الطلب الفعلي عشان يستفسر عن السماح بالـ method والـ headers المطلوبة.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as API
    B->>S: OPTIONS /post
    Note right of B: Origin, requested method and headers
    S-->>B: CORS permission headers
    alt Permission accepted
        B->>S: Actual request
        S-->>B: Actual response
        Note over B: Check CORS again before exposing response
    else Permission rejected
        Note over B: Actual request not sent
    end
```

مثال الدرس:

```bash
curl -s -D - -o /dev/null -X OPTIONS https://httpbin.org/post \
  -H 'Origin: http://localhost:8000' \
  -H 'Access-Control-Request-Method: POST' \
  -H 'Access-Control-Request-Headers: content-type'
```

الـ response ممكن يتضمن `Access-Control-Allow-Methods` و`Access-Control-Allow-Headers` و`Access-Control-Max-Age`. الأخير بيسمح بتخزين نتيجة الـ preflight مؤقتا، مع مراعاة حدود المتصفح.

مش كل POST بيعمل preflight، ومش كل GET بيتخطاه. طلب GET بـ custom header ممكن يحتاج preflight، وPOST بـ `application/x-www-form-urlencoded` ممكن ميتطلبوش لو باقي الشروط متحققة. الـ POST بـ `application/json` عادة يحتاج preflight لو cross-origin.

أهم نقطة: الـ preflight مش موافقة على صلاحية المستخدم، ومش ضمان إن العملية مش هتغير state. هو جزء من browser policy. السيرفر لسه لازم يتحقق من كل request فعلي.

## 17. ليه curl مش بيطلع CORS error؟

لأن curl مش بيشغل صفحات JavaScript من origins مختلفة ومش بيطبق SOP زي المتصفح. لو السيرفر رد عليه ببيانات، يقدر يعرضها حتى لو CORS headers مش موجودة.

لو curl نجح والمتصفح فشل، ده ممكن يكون بسبب CORS، أو اختلاف credentials، أو headers، أو عنوان الطلب. لازم أقارن الطلبين بدل ما أعتبر نجاح واحد دليل على إن التاني لازم ينجح.

كمان لو كتبت Origin بإيدي في curl، ده مجرد header أنا اخترته. مش دليل على هويتي أو إني فعلا جاي من الصفحة دي.

---

## 18. التطبيق العملي — Acme Shop

هشتغل بالترتيب ده على اللاب المحلي، وأغيّر حاجة واحدة كل مرة عشان أعرف سبب النتيجة.

### تجربة 1 — الـ Source والـ DOM

- أشغل اللاب من مجلد `acme-shop` باستخدام `docker compose up -d --build`.
- أفتح `http://localhost:8000/` وأقارن View Source مع Elements ومع رد الـ document في Network.
- أكتب `document.querySelector('#products').children.length` في Console بعد تحميل المنتجات.
- أسجل مين أنشأ عناصر المنتجات، وهل كانت موجودة في الـ HTML الأصلي ولا اتبنت بعد API response.

### تجربة 2 — الفرق بين النص والـ Markup

داخل Console في اللاب، أستخدم عنصر منفصل للتجربة:

```javascript
const demo = document.createElement('div');
demo.textContent = '<b>test</b>';
console.log(demo.outerHTML);
demo.innerHTML = '<b>test</b>';
console.log(demo.outerHTML);
```

أتوقع في الحالة الأولى النص يتعامل معاه كنص، وفي التانية يظهر عنصر `b` فعلي. التجربة بتوضح اختلاف الـ parsing، مش إثبات XSS في Acme Shop. إثبات XSS محتاج input يمكن التحكم فيه ومسار وصوله لـ unsafe sink وسياق تنفيذ قابل للإثبات.

### تجربة 3 — عداد السلة والـ Trusted State

أراقب Network وأنا بدوس Add. بناء على snippet الكورس، العداد بيتغير محليا باستخدام JavaScript. لو مفيش request، ده دليل إن الحركة دي نفسها ما بعتتش تحديث للسيرفر، مش دليل على إن كل عمليات السلة في كل التطبيقات محلية.

### تجربة 4 — تتبع البحث

أفتح Network وأكتب حروف البحث بالتدريج. أسجل query وInitiator وStatus وResponse ووقت وصول كل request. أقارن آخر نتيجة مع آخر قيمة كتبتها، وأراجع إذا كان الرد القديم ممكن يغطي الرد الجديد.

### تجربة 5 — حدود المتصفح

أقارن تشغيل الصفحة من السيرفر بفتح الملف مباشرة. وأراجع الـ CORS headers بالأوامر اللي فوق، وأفرق بين رد الـ curl وبين إمكانية قراءة نفس الرد من JavaScript في المتصفح. لو عايز أثبت enforcement نفسه لازم أستخدم صفحتين من origins مختلفين داخل بيئة اختبار، مش curl لوحده.

---

## 19. الربط بين الوحدة والثغرات اللي هدرسها بعدين

| المفهوم | علاقته بالأمن |
|---|---|
| DOM وJavaScript sinks | فهم DOM XSS ومسار الـ input |
| Client-side state | فهم الثقة الغلط في قرارات الواجهة |
| Fetch وAPI requests | تتبع الـ endpoints والبيانات الفعلية |
| Origin وSOP | فهم عزل المواقع وسياق تنفيذ الكود |
| CORS | فهم السماح بقراءة بيانات cross-origin |
| Cookies مع cross-origin requests | أساس لفهم CSRF وإدارة الجلسات |
| Async response ordering | مشاكل التزامن، مش بالضرورة ثغرة |

مش مطلوب مني أحفظ استغلالات دلوقتي. المطلوب أفهم السلوك الطبيعي عشان لما أشوف سلوك مختلف أعرف أحقق فيه بالدليل.

## 20. قالب تسجيل التجارب

- **Predict:** أنا متوقع يحصل إيه وليه؟
- **Observed:** إيه اللي ظهر فعلا في Network وConsole وElements؟
- **Why:** أنهي طبقة فسرت السلوك؟
- **Changed:** إيه المتغير الوحيد اللي غيرته؟
- **Attacker Angle:** إيه الافتراض الأمني اللي ممكن أختبره؟
- **Questions:** إيه اللي لسه محتاج دليل؟

## 21. أختبر نفسي قبل الوحدة الرابعة

- [ ] أشرح الفرق بين HTML source والـ live DOM من غير ما أخلط بينهم.
- [ ] أشرح ليه `display: none` مش وسيلة لحماية البيانات.
- [ ] أتتبع input من مصدره لحد الـ DOM sink وأفرق بين النص والـ markup.
- [ ] أفهم توقيت تنفيذ scripts والـ event delegation.
- [ ] أحدد الطلب اللي بدأه JavaScript من الـ Initiator.
- [ ] أفرق بين fetch rejection وHTTP error وJSON parsing failure.
- [ ] أحدد إذا كان عنوانين same-origin ولا cross-origin.
- [ ] أشرح الفرق بين إرسال request وقراءة response.
- [ ] أشرح إمتى الـ preflight ممكن يحصل وليه مش authorization.
- [ ] أفرق بين تعديل الـ UI وتغيير الـ server-side state.
- [ ] أقدر أوضح security impact قبل ما أسمي سلوك معين vulnerability.

**الخلاصة اللي هفتكرها:** المتصفح بيشغل الكود وبيفسر البيانات وبيفرض حدود معينة على الكود. لكنه مش مصدر الحقيقة لقرارات السيرفر. اللي ظاهر على الشاشة مش بالضرورة هو اللي السيرفر بعته، واللي المتصفح منعه مش بالضرورة هو اللي السيرفر رفضه. دوري إني أفصل المسؤوليات دي وأثبت كل نتيجة بالدليل.

> الملاحظات مبنية على صور الوحدة التالتة، والأمثلة العملية خطوات للتجربة ونتائج متوقعة، مش سجل تنفيذ فعلي للاب.
