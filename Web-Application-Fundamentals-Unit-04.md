# الوحدة الرابعة — قرارات السيرفر وحالة التطبيق

> Web Application Fundamentals — Unit 04 | ملاحظات المذاكرة من منظور Web Pentesting

## 1. أنا هنا بتعلم إيه؟

الوحدة اللي فاتت كانت عن المتصفح: إزاي بيبني الـ DOM، ويشغل JavaScript، ويبعت Requests، ويطبق قواعد زي SOP وCORS. الوحدة دي بتبدأ من الناحية التانية من الاتصال: لما الـ Request يوصل للسيرفر، مين بيقرر إن العملية دي مسموحة؟ وعلى أساس إيه؟ وإيه اللي بيحصل للبيانات بعدها؟

بالنسبة لي كبنتستر، أهم حاجة مش إني أعرف أبعت Request مختلف عن اللي الواجهة بتبعته. المهم أفهم القرار اللي الـ Request بيحاول يأثر عليه، والـ assumptions اللي الكود مبني عليها.

لو متجر بيمنعني أكتب كمية سالبة في الـ UI، ده مش دليل إن الـ backend بيرفضها. ولو الـ API رجعت 201، ده مش لوحده دليل إن كل أجزاء عملية الشراء اتسجلت بشكل صحيح. لازم أتتبع القرار وأشوف أثره الحقيقي على الـ state.

```mermaid
flowchart TD
 A[Client request] --> B[Routing]
 B --> C[Authentication / Authorization]
 C --> D[Parsing and Validation]
 D --> E[Read trusted state]
 E --> F[Business logic]
 F --> G[Database transaction]
 G --> H[HTTP response]
```

الرسمة نموذج ذهني، مش ترتيب إجباري لكل framework. بعض الـ middleware والـ hooks ممكن تشتغل قبل اختيار الـ handler أو في مراحل مختلفة.

## 2. الـ Routing — الطلب بيروح لمين؟

السيرفر مش بيشغل كل الكود الموجود عنده لكل طلب. الـ framework بيحدد الـ handler المناسب بناءً على الـ path والـ HTTP method، بالإضافة لقواعد الـ routing الموجودة في التطبيق.

من كود Acme Shop في `backend/app.py`:

```python
@app.route('/api/products')
def products():
    ...

@app.route('/api/orders', methods=['POST'])
def create_order():
    ...
```

الـ `/api/products` مسؤول عن المنتجات، والـ `POST /api/orders` مسؤول عن إنشاء طلب. الاتنين ممكن يكونوا في نفس الملف ونفس الـ process، لكن كل واحد ليه منطق مختلف.

لو طلبت path مش موجود، المتوقع عادة 404. ولو الـ path موجود لكن الـ method مش مسموح، المتوقع عادة 405. بس التطبيق ممكن يكون عنده catch-all route أو error handler يغير السلوك. كمان ممكن يكون الرد جاي من reverse proxy قبل التطبيق نفسه.

### من منظور هجومي

أنا محتاج أعمل خريطة للـ endpoints مش خريطة صفحات بس. الصفحة الواحدة ممكن تكلم أكتر من API، والـ API الواحدة ممكن تخدم متصفح وموبايل في نفس الوقت.

الأسئلة اللي تهمني:

- هل فيه أكتر من method لنفس الـ path؟ وهل كل method بتطبق نفس قواعد الصلاحيات المناسبة ليها؟
- هل فيه middleware مشتركة، ولا كل handler مسؤول بنفسه عن التحقق؟
- هل الرد اللي شايفه ناتج عن routing، ولا عن قرار داخل الـ business logic؟

مش كل 404 معناها إن الـ endpoint مش موجود، ومش كل 405 معناها إن مفيش كود اتنفذ. عشان أثبت السبب أحتاج دليل من الـ logs أو الكود في اللاب.

## 3. الـ Request Handler — المكان اللي الطلب بيتحول فيه لقرار

الـ handler هو الدالة اللي بتتعامل مع العملية المطلوبة. في مثال الشراء:

```python
@app.route('/api/orders', methods=['POST'])
@login_required
def create_order():
    payload = request.get_json(silent=True) or {}
    items = payload.get('items')

    if not isinstance(items, list) or not items:
        return jsonify({'error': 'a non-empty items list is required'}), 400
```

هنا الـ decorator اسمه `login_required`، وهدفه يمنع الطلب غير المسجل من الوصول لمنطق الشراء. لكن وجود الاسم لوحده مش كفاية عشان أحكم على صحة تنفيذه أو على الـ authorization.

بعد كده `request.get_json()` بتحول الـ JSON اللي جاي في الـ HTTP body لقيم Python. واستخدام `silent=True` بيخلي بعض أخطاء قراءة الـ JSON ترجع `None` بدل ما تطلع exception، و`or {}` بيستخدم object فاضي لو القيمة غير truthy.

فيه نقطة دقيقة هنا: لو الـ JSON صالح لكنه عبارة عن list غير فاضية مثلًا، فالـ `or {}` مش هتحوله لـ dict، واستدعاء `.get()` ممكن يفشل. ده احتمال مستنتج من الجزء المعروض من الكود، مش ثغرة مؤكدة في التطبيق الكامل.

### الفرق بين Authentication وAuthorization وValidation

- الـ Authentication: مين صاحب الطلب؟
- الـ Authorization: هل صاحب الطلب ده مسموح له ينفذ العملية دي على الـ resource ده بالذات؟
- الـ Validation: هل البيانات اللي وصلت صالحة من حيث الشكل والقيم وقواعد العملية؟

ممكن أكون logged in، والـ JSON بتاعي صحيح، وبرضه مش من حقي أقرأ order خاص بمستخدم تاني. كل سؤال من دول مستقل عن التاني.

## 4. الـ Parsing والـ Validation — القيمة مش معناها إنها صالحة

الكود في الكورس بيقرأ المنتجات والكميات بالشكل ده:

```python
wanted = {}
for item in items:
    if not isinstance(item, dict):
        return jsonify({'error': 'each item must be an object'}), 400
    try:
        product_id = int(item.get('product_id'))
        qty = int(item.get('qty'))
    except (TypeError, ValueError):
        return jsonify({'error': 'product_id and qty must be whole numbers'}), 400
    if qty < 1:
        return jsonify({'error': 'qty must be at least 1'}), 400
    wanted[product_id] = wanted.get(product_id, 0) + qty
```

اللي حاصل هنا إن الكود بيتأكد إن كل item عبارة عن object، وبيحاول يحول الـ ID والكمية لأرقام، وبيرفض الكمية الأقل من واحد، وبعدين بيجمع الكميات لو نفس المنتج متكرر.

### الفرق بين Type Conversion وType Validation

استخدام `int()` مش معناه إن القيمة الأصلية كانت integer. في Python مثلًا:

```python
int('3')    # 3
int(2.9)    # 2
int(True)   # 1
```

ده معناه إن الكود بيقبل أشكال مختلفة ويحولها. ممكن يكون ده مقصود، وممكن يكون مخالف للـ API contract. لو المطلوب integer حقيقي من JSON، يبقى لازم أميز بين التحويل والتحقق الصارم من النوع.

مثال تعليمي على تحقق صارم، مش الكود الأصلي للكورس:

```python
if type(qty) is not int or not 1 <= qty <= MAX_QTY:
    return jsonify({'error': 'invalid quantity'}), 400
```

الـ `MAX_QTY` هنا لازم يتحدد حسب قواعد المتجر، مش رقم عشوائي. ولو فيه حد أقصى للكمية لازم يتطبق على الإجمالي بعد تجميع العناصر المتكررة كمان.

### ليه التجميع مهم؟

لو الـ Request فيه نفس المنتج مرتين بكمية 2 و3، القرار الصحيح عن المخزون لازم يراعي إجمالي 5. التحقق من كل item لوحده ممكن ما يكفيش لو الاتنين بيتنافسوا على نفس المخزون.

دي بداية التفكير في الـ Business Logic Vulnerabilities: المشكلة مش بالضرورة input بيكسر syntax، ممكن تكون قيمة مقبولة شكليًا لكن معناها بيكسر قاعدة في التطبيق.

## 5. الـ Response كدليل على القرار

في الكورس، الطلب اللي فيه `items` فاضية رجع 400، والطلب اللي فيه منتج غير موجود رجع 404.

```json
{"items": []}
```

النتيجة المعروضة:

```text
HTTP 400
{"error":"a non-empty items list is required"}
```

وفي حالة المنتج 99، المثال المعروض رجع:

```text
HTTP 404
{"error":"unknown product_id: 99"}
```

الفرق إن الطلب الأول ناقص من حيث الشكل المطلوب، والتاني شكله مقبول لكن الـ resource المطلوب مش موجود في حالة اللاب وقت التجربة.

مش معنى إن الاتنين فشلوا إنهم وصلوا لنفس الجزء من الكود. كل return ممكن يمثل decision point مختلف.

بالنسبة لي، الـ status code والـ body والـ headers والـ timing أدلة تساعدني أبني فرضية، لكنها مش إثبات كامل عن التنفيذ الداخلي. والـ 500 مش معناه تلقائيًا وجود Injection؛ ممكن يكون exception عادي أو dependency واقعة.

## 6. أعمار البيانات — الـ State بتعيش فين ولحد إمتى؟

فيه فرق كبير بين بيانات بتعيش طول الطلب، وبيانات طول تشغيل الـ process، وبيانات بتعيش بعد إعادة التشغيل.

### أ. الـ Request-scoped state

```python
@app.before_request
def start_request():
    g.req_id = uuid.uuid4().hex[:8]
    g.start = time.perf_counter()
```

الكورس بيستخدم `g` لتخزين الـ request ID ووقت البداية. في Flask، الـ `g` مرتبطة بالـ application context، والـ context ده عادة بيتفتح مع كل request ويتقفل بعده. مش مكان لتخزين بيانات المستخدم بين الطلبات.

الـ `finish_request` في المثال بيرجع الـ ID في `X-Request-ID` ويسجله في الـ logs. ده بيسهل أربط اللي شفته من ناحية الـ client بالطلب اللي اتعالج فعلاً في السيرفر.

```bash
curl -4 -sS -D - -o /dev/null 'http://localhost:8000/api/products?q=cable'
docker compose logs --since 1m web
```

أقارن الـ ID في الرد بالـ ID في السجل. الرقم والوقت واسم النسخة اللي خدمت الطلب هيتغيروا، فمش المفروض أنقل قيم الكورس على إنها نتائج تجربتي.

الوقت في الـ log هو مدة القياس داخل التطبيق حسب مكان بداية ونهاية القياس، مش بالضرورة الـ end-to-end latency اللي المتصفح شايفها.

### ب. الـ Process-scoped state

```python
engine = create_engine(DATABASE_URL, pool_pre_ping=True)
```

الـ engine بيتعمل عند تحميل الـ module في الـ process، وبيوفر إدارة اتصالات الـ database وإعادة استخدامها من خلال الـ connection pool. مش كل request محتاج يبني engine جديد.

لو التطبيق شغال بأكتر من worker أو instance، مش لازم كلهم يشتركوا في نفس الـ memory. أي state متخزنة محليًا ممكن تختلف بين نسخة والتانية وتضيع مع restart.

### ج. الـ Persistent state

الـ database بتخزن بيانات المفروض تفضل موجودة بعد restart عادي للتطبيق طالما التخزين نفسه محفوظ. زي المنتجات والطلبات والمخزون.

الاستمرارية مش معناها إن كل قيمة في الـ database صحيحة أو موثوق فيها بشكل مطلق. ممكن بيانات مستخدم غير موثوقة تكون اتخزنت بالفعل. لازم أعرف مين كتبها، وإيه القيود اللي اتحققت وقت الكتابة.

### د. الـ Client-side state

```javascript
let cart = 0;
```

عداد السلة في Acme Shop في المرحلة دي مجرد متغير في الصفحة، والضغط على الزر بيغيره محليًا من غير Request شراء. الـ refresh ممكن يرجعه للصفر. تغييره من الـ Console مش معناه إني عدلت order أو stock عند السيرفر.

**القاعدة اللي لازم تثبت في دماغي:** كل state ليها owner وlifetime وscope. لو مش عارف التلاتة، مش هعرف أحدد أثر التغيير اللي عملته.

## 7. الـ Client Claim مقابل الـ Server Truth

الـ client بيقول أنا عايز أشتري product ID معين بكمية معينة. ده طلب، مش حقيقة عن السعر ولا المخزون ولا هوية المشتري.

في الكورس:

```python
total = sum(found[pid]['price'] * qty for pid, qty in wanted.items())
```

السيرفر بيقرأ السعر من الـ database وبيحسب الإجمالي بنفسه، بدل ما يصدق رقم السعر اللي ممكن يكون جاي من الواجهة.

مثال: الـ request فيه `product_id: 2` و`qty: 2`. الكورس عرض إجمالي 800، وهو ناتج من السعر المخزن وقتها، مش رقم اتبعت من الـ client.

### طريقة تفكيري في أي عملية شراء

أحدد مصدر كل قيمة مؤثرة في القرار:

- الـ product ID والكمية: اختيار من المستخدم، لازم يتراجع.
- الـ price والـ stock: حالة التطبيق اللي السيرفر بيقرأها من المصدر المسؤول.
- الـ user ID: مستمد من الهوية المتحقق منها، مش مجرد ادعاء في JSON.
- الـ discount أو صلاحية الشراء: قواعد لازم الـ backend يطبقها.

الـ Trust Boundary مش بتختفي عشان الـ request جاي من frontend أنا اللي كاتبه. أي client يقدر يبعت HTTP بنفسه.

## 8. الـ Relational Database — البيانات وعلاقتها ببعض

الـ MySQL في Acme Shop بتنظم البيانات في tables. كل row بيمثل record وكل column بيمثل قيمة أو خاصية.

الـ primary key بيميز الصف، والـ foreign key بيربط صف بصف في جدول تاني لو القيد متعرف ومطبق. مثلًا `orders.user_id` بيربط الطلب بصاحب الحساب.

```mermaid
erDiagram
 USERS ||--o{ ORDERS : owns
 ORDERS ||--o{ ORDER_ITEMS : contains
 PRODUCTS ||--o{ ORDER_ITEMS : references
```

الرسمة تبسيط للعلاقات المذكورة في الدروس، مش استخراج كامل للـ schema.

وجود foreign key ممكن يمنع تسجيل طلب مرتبط بمستخدم غير موجود، لكنه مش بيقرر إن المستخدم الحالي من حقه يشوف الطلب ده. دي مسؤولية الـ authorization.

## 9. لغة SQL — القراءة مختلفة عن الكتابة

أهم أربع عمليات في الدرس:

- الـ `SELECT` لقراءة البيانات.
- الـ `INSERT` لإضافة rows جديدة.
- الـ `UPDATE` لتعديل rows موجودة.
- الـ `DELETE` لحذف rows.

الـ `WHERE` هو الشرط اللي بيحدد نطاق الصفوف اللي العملية هتأثر عليها أو ترجعها. في القراءة ممكن أستخدم `COUNT(*)` عشان أفهم حجم النطاق قبل أي تعديل.

```sql
SELECT COUNT(*) AS all_rows FROM products;
SELECT COUNT(*) AS matches_id_3 FROM products WHERE id = 3;
SELECT COUNT(*) AS matches_in_stock FROM products WHERE stock > 0;
```

الكورس عرض 6 منتجات إجمالًا، وصف واحد للـ ID رقم 3، و5 منتجات بمخزون موجب. دي حالة بيانات المثال فقط.

لو الـ `UPDATE` من غير WHERE، ممكن يعدل كل الصفوف. لكن حتى مع WHERE صحيح شكليًا لازم الشرط يطابق قاعدة العملية. عدد الصفوف المطابقة مش شرط يساوي عدد الصفوف اللي اتغيرت فعلاً؛ ممكن قيمة التعديل تكون زي القيمة القديمة أو الحالة تتغير بين القراءة والكتابة.

## 10. أتتبع عملية الشراء من الـ Handler للـ Database

في الـ backend، الشراء مش مجرد INSERT واحد. الكورس بيعرض أربع خطوات أساسية:

```sql
SELECT id, price, stock FROM products WHERE id IN (...) FOR UPDATE;
INSERT INTO orders (user_id, total) VALUES (...);
INSERT INTO order_items (order_id, product_id, qty, unit_price) VALUES (...);
UPDATE products SET stock = stock - :qty WHERE id = :id;
```

ده تمثيل مبسط للـ SQL المعروض، مش script جاهز للتنفيذ. السيرفر بيقرأ المنتجات والسعر والمخزون، يحسب الإجمالي ويتأكد من الشروط، ويسجل الطلب وتفاصيله ويخصم المخزون.

الـ `unit_price` اللي بيتحفظ مع الـ order item مهم عشان السعر وقت الشراء يفضل معروف حتى لو سعر المنتج اتغير بعد كده.

بالنسبة لي، نقطة الاختبار الأساسية إن العملية الواحدة من منظور المستخدم ممكن تبقى مجموعة قرارات وكتابات من منظور السيرفر. عشان أفهم الأثر الأمني لازم أعرف كل الكتابات المرتبطة بيها، مش مجرد أول response.

## 11. رحلة الـ Input من المستخدم لحد SQL — البيانات مش لغة

لما المستخدم يكتب `cable` في البحث، الـ frontend بيبعت القيمة في query parameter اسمه `q`. الـ handler بيقرأها، ويبني الاستعلام، والـ database بترجع الصفوف المطابقة، والتطبيق بيحولها لـ JSON، والـ frontend بيعرضها.

```mermaid
flowchart LR
 A[Search input] --> B[GET /api/products]
 B --> C[Handler reads q]
 C --> D[Parameterized SQL]
 D --> E[MySQL rows]
 E --> F[JSON response]
 F --> G[DOM update]
```

أهم سؤال أمني هنا: هل قيمة المستخدم دخلت كـ data، ولا دخلت كجزء من تعليمات SQL نفسها؟

من الكود المعروض في الكورس:

```python
rows = db.execute(
    text(
        'SELECT id, name, description, price, stock FROM products '
        'WHERE name LIKE :term OR description LIKE :term '
        'ORDER BY name'
    ),
    {'term': f'%{term}%'}
).mappings().all()
```

الـ SQL structure محددة في الكود، والـ `:term` عبارة عن bind parameter. القيمة بتتبعت بشكل منفصل للـ SQLAlchemy والـ driver حسب آلية التنفيذ. الهدف إن القيمة ما تغيرش معنى أو تركيب الاستعلام.

علامات `%` هنا ليها معنى خاص في `LIKE`: أي عدد من الحروف. و`_` بتطابق حرف واحد. الـ parameterization بتحمي حدود الـ SQL syntax، لكنها مش بتلغي دلالة الـ wildcards جوه القيمة. لو البحث مطلوب منه يطابق الحروف دي حرفيًا، محتاج معالجة خاصة حسب الـ database.

### الفرق بين Parameterization وString Concatenation

لو الكود بيكوّن نص الاستعلام عن طريق دمج input غير موثوق مباشرة في الـ SQL string، الحدود بين البيانات والتعليمات ممكن تضيع. ده أساس فهم SQL Injection.

مش كل استخدام لـ f-string ثغرة: في الكود اللي فوق الـ f-string بتكوّن **قيمة الـ parameter** مش نص الاستعلام. لازم أشوف مكان دخول القيمة بالضبط قبل ما أحكم.

ومش كل query مكتوبة باستخدام ORM آمنة تلقائيًا، لأن ممكن المطور يستخدم raw SQL بطريقة غلط. وفيه أجزاء من الاستعلام زي أسماء الأعمدة واتجاه الترتيب مش بتتعامل عادة كـ bind values؛ لو بتتحدد من المستخدم، لازم الاختيار يبقى من allowlist معروفة.

### تجربة من الكورس — قيمة فيها apostrophe

```bash
curl -sS -o /dev/null -w 'status=%{http_code}\n' \
  -G --data-urlencode "q=O'Reilly" \
  'http://localhost:8000/api/products'
```

النتيجة المعروضة في الكورس 200. ده يثبت إن الطلب ده رجع HTTP success في المثال، لكنه مش دليل لوحده إن كل الاستعلامات آمنة، أو حتى إن البحث رجع النتيجة الصح. الـ body هنا متخفي بسبب `-o /dev/null`.

في الـ white-box lab أراجع مصدر القيمة، وأشوف إنها bind parameter، وأقارن نتايج البحث والـ logs. لو عندي بس الـ HTTP response، أفرق بين الملاحظة والفرضية، وما أسميش السلوك ثغرة من غير إثبات.

### مشاهدة SQL من جوه اللاب

الكورس بيشغّل MySQL General Log لفترة قصيرة عشان يربط طلب البحث بالاستعلام الفعلي. الأداة دي بتسجل استعلامات من مصادر متعددة، فممكن تسجل بيانات حساسة وتزود استهلاك التخزين. أستخدمها في اللاب المحلي بس، وأقفلها بعد الملاحظة، وأتأكد من حالة الإعداد قبل وبعد التجربة.

ظهور قيمة البحث داخل نص الاستعلام في الـ log مش دليل إن الكود استخدم string concatenation؛ طريقة عرض الـ driver أو الـ database للقيم ممكن تبيّن الاستعلام النهائي بعد التعامل مع الـ parameters. المرجع الأهم هنا الكود وطريقة الـ binding.

## 12. الـ Transactions — العملية كلها تنجح أو كلها تتراجع

تخيل إن المتجر سجل order جديد وخصم المخزون، لكن فشل في تسجيل تفاصيل المنتجات. أو سجل الطلب بكل تفاصيله وفشل في خصم المخزون. الحالتين ممكن يخلوا حالة التطبيق غير متسقة.

عشان كده الكورس بيحط عمليات الشراء جوه Transaction واحدة:

```python
with Session(engine) as db:
    with db.begin():
        ...  # order, order_items, stock operations
```

الـ transaction بتجمع التغييرات اللي لازم تتعامل كوحدة واحدة. الـ `COMMIT` بيثبتها، والـ `ROLLBACK` بيرجع التغييرات غير المثبتة داخل الحدود دي، بشرط استخدام تخزين وعمليات بتدعم الـ transactions.

في المثال، `db.begin()` بتدير العملية باستخدام context manager. الخروج الطبيعي عادة بيعمل commit، وخروج exception من الـ block بيعمل rollback. لكن لو المطور رجّع error response بشكل طبيعي بعد ما نفذ بعض الكتابات، ده مش بالضرورة يؤدي لـ rollback. لازم أراجع مكان كل return وكل write وكل exception.

### القواعد اللي لازم تفضل صحيحة — Business Invariants

الـ invariant عبارة عن قاعدة المفروض تفضل صحيحة مهما اتغيرت حالة التطبيق. في المتجر مثلًا:

- المخزون ما ينزلش تحت الصفر.
- كل order ناجح مرتبط بالـ order items بتاعته.
- الإجمالي يطابق الكميات والأسعار المعتمدة وقت الشراء.
- المخزون يتخصم بما يتناسب مع الطلبات المقبولة.

الـ transaction بتساعد على الحفاظ على القواعد دي، لكنها مش بتفهمها من نفسها. لو الـ business logic غلط، ممكن الـ database تعمل commit لبيانات غلط لكن متسقة من وجهة نظر القيود الموجودة.

### الأربع خصائص — ACID (توسّع لفهم الدرس)

- الـ Atomicity: مجموعة التغييرات تتنفذ كوحدة واحدة أو تتراجع.
- الـ Consistency: الانتقال بين حالات تحترم القيود والقواعد المطبقة فعليًا.
- الـ Isolation: طريقة رؤية وتأثير الـ transactions المتزامنة على بعضها حسب isolation level.
- الـ Durability: التغييرات المثبتة تفضل محفوظة وفق ضمانات وإعدادات نظام التخزين.

مش لازم أحفظ تعريفات بس. المهم أعرف أي خاصية التطبيق محتاجها في كل عملية وأي افتراض ممكن ينهار.

### تجربة الـ Rollback من الكورس

داخل اتصال MySQL واحد في Acme Shop، وعلى قاعدة بيانات التدريب فقط:

```sql
SELECT id, name, stock FROM products WHERE id = 3;
START TRANSACTION;
UPDATE products SET stock = stock - 1 WHERE id = 3 AND stock > 0;
SELECT id, name, stock FROM products WHERE id = 3;
ROLLBACK;
SELECT id, name, stock FROM products WHERE id = 3;
```

المثال في الكورس كان 38 ثم 37 ثم 38. المهم عندي مش الرقم نفسه؛ المهم إني شفت التغيير داخل الـ transaction وبعد الـ rollback رجع للوضع الأول. لازم كل الأوامر تتنفذ في نفس الاتصال، وممنوع أطبق تجربة تعديل البيانات دي على production.

التجربة دي تثبت سلوك الـ rollback في المسار اللي نفذته، مش إن كل مسارات الشراء في التطبيق بتعمل rollback صح.

### الحدود الخارجية للـ Transaction

لو التطبيق بعت email أو طلب لخدمة دفع خارجية، وعمل rollback بعد كده، الـ database مش هتقدر ترجع الرسالة أو الدفع بمجرد الـ rollback. الآثار الخارجية محتاجة تصميم منفصل زي transactional outbox، أو compensating operations، أو idempotency حسب طبيعة العملية. دي توسعة عن الدرس، لكنها مهمة عشان ما أفترضش إن كل حاجة بتحصل في نفس الـ transaction.

## 13. الـ Row Lock والـ Race Conditions

وجود Transaction لوحده مش معناه إن كل مشاكل الـ concurrency اتحلت.

تخيل منتج باقي منه قطعة واحدة، وطلبين شراء وصلوا في وقت متقارب. لو الاتنين قرأوا نفس قيمة المخزون قبل ما أي واحد يكتب، ممكن الاتنين يبنوا القرار على نفس الحالة القديمة. دي مشكلة check-then-act: التحقق حصل في وقت، والتنفيذ حصل في وقت تاني، والحالة اتغيرت في النص.

الكورس بيستخدم locking read:

```sql
SELECT id, price, stock FROM products WHERE id IN (...) FOR UPDATE;
```

الـ `FOR UPDATE` بيطلب قفل على الصفوف المعنية داخل الـ transaction. في السيناريو المعتاد مع InnoDB، الـ transaction التانية اللي بتحاول تعمل locking read متعارض تستنى الأولى تخلص، وبعدها تتعامل مع الحالة الحالية وفق قواعد المحرك والـ isolation level.

```mermaid
sequenceDiagram
 participant A as Request A
 participant D as Database
 participant B as Request B
 A->>D: Lock and read stock
 D-->>A: Stock = 1
 B->>D: Attempt conflicting lock
 Note over B,D: B waits
 A->>D: Update stock and commit
 D-->>B: Lock acquired, current stock = 0
 Note over B: Recheck business rule
```

الرسمة توضيح للسيناريو المتوقع، مش نتيجة اختبار concurrency حصل فعلاً في الكورس.

الـ lock لازم يغطي القراءة والقرار والكتابة في نفس transaction. والـ backend لازم يراجع المخزون بعد الحصول على القفل. ولو فيه أكتر من صف، ترتيب الحصول على الأقفال والـ indexes ممكن يأثروا على الأداء والـ deadlocks. وجود `FOR UPDATE` في سطر واحد مش دليل كافي إن كل العمليات اللي بتعدل المخزون ماشية بنفس القواعد.

### عقلية المهاجم هنا

أنا ببص على العملية باعتبارها state transition، مش مجرد request وresponse. هل قاعدة العمل بتفضل صحيحة لو حصلت عمليتين في نفس الوقت؟ هل فيه مسار تاني بيعدل نفس المورد؟ هل التطبيق بيعالج تكرار الطلبات أو فشل الاتصال بشكل سليم؟

اختبار الـ concurrency لازم يبقى في بيئة مصرح بيها، ببيانات تدريبية وعدد محدود من الطلبات. الدليل الحقيقي هو مقارنة الحالة قبل وبعد ومعرفة عدد العمليات اللي اتقبلت، مش مجرد إن الطلبات رجعت في أوقات متقاربة.

## 14. تتبع شراء حقيقي داخل Acme Shop

التجربة دي بتربط كل اللي فات. هنستخدم session منفصلة عن المتصفح، وننفذ عملية شراء واحدة، وبعدين نقرأ الحالة المحفوظة بدل ما نفترض نجاح العملية من الـ status code بس.

### أ. تجهيز الـ Session

أشغّل اللاب من فولدر `acme-shop`، وأستخدم بيانات حساب التدريب الموجودة عندي في ملفات الكورس. عنوان البريد متخفي في الصور، فمش هفترض إنه عنوان معين.

```bash
read -r LAB_EMAIL
read -rs LAB_PASSWORD
printf '\n'
jar=$(mktemp /tmp/acme-unit04.XXXXXX)
chmod 600 "$jar"
```

أستخدم بيانات التدريب لتسجيل الدخول بالطريقة المذكورة في الكورس. المثال التالي بيحتاج `jq` عشان يبني JSON سليم؛ لو مش موجود أستخدم أمر تسجيل الدخول الأصلي في اللاب مع بيانات الحساب الصحيحة.

```bash
jq -n --arg email "$LAB_EMAIL" --arg password "$LAB_PASSWORD" \
  '{email:$email,password:$password}' | \
  curl -sS -c "$jar" -H 'Content-Type: application/json' \
  --data-binary @- http://localhost:8000/api/login
unset LAB_PASSWORD
csrf=$(awk '$6 == "csrf_token" {print $7}' "$jar" | tail -1)
```

ملف الـ cookie jar فيه بيانات session، فلا أشاركه ولا أطبعه في تقرير. وجود الـ cookie مش معناه إن الـ login ناجح تلقائيًا؛ أراجع نتيجة تسجيل الدخول والـ session قبل الشراء. موضوع الهوية والـ CSRF هيتشرح بالتفصيل في الوحدة الخامسة.

### ب. تسجيل حالة المنتج قبل الشراء

```bash
curl -sS 'http://localhost:8000/api/products?q=cable'
```

أسجل الـ product ID والـ price والـ stock. المثال اللي في الصور فيه USB-C Cable رقم 3، وسعر 90 ومخزون 40 قبل العملية. الأرقام عندي ممكن تختلف حسب التجارب اللي عملتها قبل كده.

### ج. إنشاء طلب واحد فقط

أتأكد إن الحساب بتاعي للتدريب وإن المنتج رقم 3 لسه موجود ومخزونه موجب، وإن الـ CSRF token موجود قبل التنفيذ.

```bash
curl -sS -b "$jar" -H "X-CSRF-Token: $csrf" \
  -H 'Content-Type: application/json' \
  -d '{"items":[{"product_id":3,"qty":1}]}' \
  -w '\nHTTP %{http_code}\n' \
  http://localhost:8000/api/orders
```

في الكورس النتيجة كانت 201 مع `order_id: 5` و`total: 90.0`. لو ظهر 401 أراجع الهوية، ولو 403 أراجع سبب الرفض ومنه الـ CSRF حسب تنفيذ اللاب. ما أعتبرش فشل التحقق دليل على مشكلة في الـ transaction.

لو الاتصال انقطع بعد إرسال الطلب، ما أعيدش الشراء تلقائيًا؛ لأن ممكن الـ commit يكون حصل والـ response هو اللي ما وصلش. أراجع الحالة والـ logs الأول.

### د. قراءة الطلب وحالة المخزون بعد الشراء

```bash
read -r ORDER_ID
curl -sS -b "$jar" "http://localhost:8000/api/orders/$ORDER_ID"
curl -sS 'http://localhost:8000/api/products?q=cable'
```

أدخل رقم الطلب اللي رجع من نفس تجربتي. في الصور، قراءة الطلب أثبتت تفاصيل المنتج والكمية والسعر، والمخزون نزل من 40 لـ 39. ده أقوى من مجرد 201 لأنه ربط الرد بالحالة اللي اتخزنت.

### هـ. إنهاء الـ Session

```bash
curl -sS -b "$jar" -c "$jar" -X POST \
  -H "X-CSRF-Token: $csrf" http://localhost:8000/api/logout
curl -sS -b "$jar" http://localhost:8000/api/me
rm -f "$jar"
unset csrf LAB_EMAIL ORDER_ID
```

الكورس عرض `{"user":null}` بعد logout. الـ logout بيقفل الجلسة المستخدمة في التجربة، لكنه مش بيرجع عملية الشراء ولا المخزون لحالتهم القديمة. ولو محتاج أنضف بيانات اللاب أستخدم إجراءات الـ reset المخصصة بعد ما أراجع أثرها؛ ما أمسحش الـ volumes عشوائيًا.

## 15. الـ Assessment — Nile Support

الفكرة إن تطبيق مختلف يستخدم Node.js وPostgreSQL، لكن نفس النموذج الذهني لسه شغال. المطلوب إني أتتبع القرار والكتابة في تطبيق مش حافظه، مش أكرر أوامر Acme Shop من غير فهم.

الملف المطلوب مراجعته هو `api/server.js`، والخدمة شغالة على `http://localhost:9000`.

### المهمة الأولى — أتتبع Validation قبل الكتابة

أسجل الدخول باستخدام بيانات حساب التدريب وأحتفظ بالـ Bearer token في متغير `TOKEN` بالطريقة الموجودة في الكورس، من غير ما أعرضه أو أنقله لمكان تاني. أتأكد من الهوية باستخدام `/api/me`.

أقرأ الـ handler المسؤول عن `POST /api/tickets`، وأحدد مكان قراءة الـ body والتحقق من `subject` و`note` و`priority`، وبداية كتابة البيانات.

```bash
curl -sS -w '\nHTTP %{http_code}\n' \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"subject":"","note":"u04 observation"}' \
  http://localhost:9000/api/tickets
```

أتوقع الرفض لو الكود بيشترط subject غير فاضي، وأسجل الرقم والـ body الفعليين. أراجع هل الرفض حصل قبل الكتابة. مش أختار status code من دماغي وأتعامل معاه كنتيجة.

### المهمة التانية — أنشئ Ticket وأثبت أثرها

قبل الإرسال أقرأ ترتيب الكتابات في الكود، وأحدد هل إنشاء الـ ticket والـ initial note محتاجين يتنفذوا كعملية واحدة. بعد كده أرسل الطلب مرة واحدة:

```bash
curl -sS -w '\nHTTP %{http_code}\n' \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"subject":"u04 operation trace","note":"first observation","priority":"normal"}' \
  http://localhost:9000/api/tickets
```

أحفظ رقم الـ ticket اللي رجع وأقرأ نفس الـ ticket:

```bash
read -r TICKET_ID
curl -sS -H "Authorization: Bearer $TOKEN" \
  "http://localhost:9000/api/tickets/$TICKET_ID"
docker compose logs --since 1m api
```

أربط الـ response والـ logs باستخدام `X-Request-ID` لو موجود. أراجع ظهور الـ note مع الـ ticket، وأميز بين إثبات إن الاتنين اتخزنوا في حالة نجاح واحدة وإثبات إنهم atomic في حالة فشل إحدى الكتابات. التاني محتاج مراجعة حدود الـ transaction أو تجربة فشل مضبوطة.

أراجع كمان handler إضافة note لطلب موجود، وأقارن حدود العملية مع إنشاء ticket جديدة: هل بيكتب في مكان واحد ولا أكتر؟ هل محتاج transaction بنفس الشكل؟ ده بيتحدد من الكود الفعلي، مش من اسم الـ endpoint.

### المهمة التالتة — تغيير محدود في الـ Validation

أغير شرط قبول `priority` فقط زي ما الكورس طالب: أضيّق القيم المسموحة إلى `low` و`normal` بدل السماح بالقيمة `high`. ما أغيرش الـ schema ولا الـ transaction ولا أحذف بيانات.

بعد حفظ نسخة من الشرط الأصلي، أعيد بناء خدمة الـ API فقط:

```bash
docker compose up -d --build api
curl -sS -H "Authorization: Bearer $TOKEN" http://localhost:9000/api/me
```

لو الـ token مبقاش صالح بعد إعادة التشغيل، أسجل الدخول تاني. أتأكد إن الخدمة جاهزة، وأتوقع نتيجة طلب بقيمة `high` قبل الإرسال:

```bash
curl -sS -w '\nHTTP %{http_code}\n' \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"subject":"u04 bounded validation","note":"check the policy","priority":"high"}' \
  http://localhost:9000/api/tickets
```

أقارن النتيجة بالتوقع، وأتأكد هل الطلب اترفض قبل الكتابة. أراجع الـ ticket القديمة عشان أثبت إن التغيير محدود في منطق الـ validation ومأثرش على البيانات الموجودة. بعدها أرجع الشرط الأصلي وأعيد بناء الخدمة وأتحقق من رجوع السلوك.

التقييم في الكورس معمول عشان أنفذه الأول بنفسي من غير AI؛ الملاحظات دي خريطة مراجعة بعد المحاولة، مش تقرير نتائج جاهز. مفيش عندي نتائج تنفيذ فعلية أو نسخة كاملة من `server.js` هنا.

## 16. أربط الوحدة بالثغرات اللي هدرسها بعد كده

دي توسعات أمنية مبنية على المفاهيم، مش ادعاء إن الثغرات دي موجودة في Acme Shop أو Nile Support.

- الـ SQL Injection: لما الحدود بين قيمة المستخدم وتعليمات SQL تضيع. الأساس اللي فهمته هو parameterization وتتبع الـ input لحد الـ query.
- الـ Broken Access Control وIDOR: لما الـ handler يعرف الـ resource لكن ما يتحققش إن المستخدم الحالي مسموح له يتعامل معاه. معرفة ID مش تصريح وصول.
- الـ Business Logic Flaws: لما العملية تقبل بيانات صحيحة شكليًا لكنها تخالف قاعدة تجارية، زي عدم التحقق من الإجماليات أو حدود الكميات.
- الـ Race Conditions: لما طلبات متزامنة تكسر invariant بسبب طريقة فصل التحقق عن التعديل أو عدم وجود تنسيق كافي.
- الـ Mass Assignment: لما التطبيق يسمح لقيم جاية من المستخدم تتحكم في fields المفروض السيرفر هو اللي يحددها، بسبب طريقة ربط الـ request بالـ model.
- الـ Information Disclosure: لما تفاصيل داخلية زي SQL errors أو stack traces تظهر لعميل مش محتاج يشوفها.
- الـ Replay وDuplicate Operations: لما نفس العملية تتنفذ مرة تانية بسبب إعادة إرسال request أو retry بعد فقدان الرد. الـ transaction مش بديل للـ idempotency.

## 17. طريقة مذاكرتي واختباري لأي Endpoint

مش هبدأ بأداة أو payload. هبدأ بخريطة صغيرة للعملية نفسها:

- أحدد الـ route والـ method والـ handler.
- أعرف مصدر الهوية ومكان التحقق من الصلاحيات.
- أحدد القيم اللي الـ client بيتحكم فيها والقيم اللي السيرفر مسؤول عنها.
- أعرف إمتى البيانات بتتقرأ وتتحول وتتراجع.
- أتتبع القيم للـ SQL أو أي خدمة تانية.
- أحدد الكتابات والـ state اللي هتتغير والـ transaction boundaries.
- أكتب الـ invariant المتوقع، وأختبره بشكل محدود في اللاب.
- أقارن الـ response بالحالة قبل وبعد وأربطها بالـ logs لو متاحة.

### قالب لكل تجربة — Predict / Observe / Explain

```text
Endpoint:
Method:
Authenticated identity:
Required permission:
Input and trust boundary:
State before:
Expected decision:
Expected state after:
Observed status and body:
Request ID / logs:
Observed state after:
Explanation:
What is still unproven:
```

الجزء الأخير مهم: أكتب إيه اللي لسه مش مثبت بدل ما أحول كل توقع لنتيجة. وفي الـ black-box assessment اللي مفيهوش logs أو source code، أحدد حدود اللي أقدر أستنتجه من الـ HTTP responses والسلوك المرئي.

## 18. أسئلة أراجع نفسي بيها

- [ ] أقدر أشرح الفرق بين routing error وvalidation error وbusiness logic rejection؟
- [ ] أقدر أشرح ليه Authentication مش كفاية لوحدها عشان أقرأ order معين؟
- [ ] فاهم الفرق بين JSON parsing وtype conversion وstrict validation؟
- [ ] أقدر أحدد تأثير تكرار نفس المنتج داخل الطلب قبل التحقق من المخزون؟
- [ ] أعرف أفرق بين request-scoped وprocess-scoped وpersistent وclient-side state؟
- [ ] أقدر أربط request بالـ logs باستخدام Request ID من غير ما أعتمد على التوقيت بس؟
- [ ] فاهم مين بيحدد السعر والهوية والكمية في عملية الشراء؟
- [ ] أقدر أشرح وظيفة primary key وforeign key وليه مش بديل للـ authorization؟
- [ ] أعرف أتتبع قيمة البحث من الـ URL لحد الـ database والـ JSON response؟
- [ ] أقدر أفرق بين parameterized query وstring concatenation من الكود؟
- [ ] فاهم ليه نجاح بحث فيه apostrophe مش دليل كافي على غياب SQL Injection؟
- [ ] أقدر أشرح الفرق بين commit وrollback وإمتى الـ context manager يعمل كل واحد؟
- [ ] فاهم ليه HTTP error response مش ضمان إن transaction اتراجعت؟
- [ ] أقدر أشرح سيناريو شراء آخر قطعة بطلبين متزامنين ودور `FOR UPDATE`؟
- [ ] فاهم ليه transaction مش ضمان لمنع duplicate orders؟
- [ ] أقدر أثبت أثر شراء واحد بقراءة الـ order والـ stock قبل وبعد؟
- [ ] أقدر أطبق نفس طريقة التفكير على Nile Support من غير الاعتماد على حفظ Acme Shop؟

## الخلاصة اللي لازم تفضل في دماغي

الوحدة دي بتعلمني إن الهجوم على تطبيق ويب في حالات كتير هو محاولة التأثير على قرار أو تغيير حالة التطبيق بطريقة مش المفروض تحصل. عشان أفهم ده لازم أعرف القرار بيتاخد فين، والبيانات اللي بيعتمد عليها جت منين، والعملية بتغير إيه، والضمان اللي بيمنع الحالة الغلط موجود في أنهي طبقة.

مش كل response غير متوقع ثغرة، ومش كل status ناجح معناه إن العملية صحيحة. اللي يفرق بين واحد بيجرب requests وواحد بيعمل security testing فعلي هو قدرته على بناء فرضية، واختبارها، وإثبات أثرها، وتحديد حدود الدليل.

---

مصدر المذكرة: التسع صور الخاصة بالوحدة الرابعة من الكورس، بما فيها الـ Assessment. الأمثلة البرمجية المعروضة من الدروس مقتطفات، وبعض الرسومات والأمثلة والتحليلات الأمنية توسعات للمذاكرة. لم يتم تشغيل اللابات أو مراجعة ملفات المشروع الكاملة أثناء إعداد المذكرة؛ النتائج الرقمية المذكورة من أمثلة الكورس، وأي نتائج خاصة بتجربتي محتاجة تسجيل بعد التنفيذ.
