# الوحدة السادسة — الملفات والخدمات الخارجية

> Web Application Fundamentals — Files & External Services

## 1. الفكرة اللي محتاج أخرج بيها من الوحدة

لحد دلوقتي كنت بتعامل مع التطبيق على إنه Browser بيبعت Request للـ Backend، والـ Backend بيتعامل مع الـ Database. لكن التطبيق الحقيقي مش بيعيش على الـ Database لوحدها. ممكن يستقبل ملفات ويحفظها في Storage، وممكن يبعت Requests لخدمات تانية عشان يكمل عملية واحدة.

من منظور الـ Pentester، كل مرة البيانات بتعدي من مكون لمكون بيظهر Trust Boundary جديد. المطلوب مني أفهم مين اختار البيانات، ومين اختار مكان تخزينها أو وجهة إرسالها، ومين مسؤول عن التحقق منها.

الوحدة فيها مسارين أساسيين: رفع واسترجاع صورة منتج في Acme Shop، وطلب سعر توصيل من خدمة Delivery منفصلة. الأمثلة والنتائج المذكورة هنا من الدروس؛ لما أنفذها عندي أسجل النتائج الفعلية بدل ما أفترض إنها مطابقة.

## 2. رحلة الملف — File Upload Lifecycle

صورة المنتج ليها رحلتين منفصلتين: رحلة من جهاز الأدمن للسيرفر وقت الرفع، ورحلة من السيرفر لجهاز الزائر وقت القراءة. بين الاتنين لازم التطبيق يحفظ الـ bytes في مكان، ويحتفظ بمرجع يوصله للمكان ده بعد انتهاء الطلب.

```mermaid
flowchart TD
 A[Admin browser] -->|Multipart POST| B[Authentication and authorization]
 B --> C[CSRF validation]
 C --> D[File parsing and validation]
 D --> E[Image normalization]
 E --> F[Persistent uploads storage]
 E --> G[Database metadata]
 H[Visitor browser] -->|GET image ID| I[Image handler]
 I --> G
 I --> F
 I -->|PNG response| H
```

الرسمة نموذج للمسؤوليات، مش إثبات لترتيب كل check في الكود. ترتيب التنفيذ الفعلي أراجعه من الـ handler والـ decorators.

### تجربة الرفع في Acme Shop

بفتح `http://localhost:8000/operations.html` وأسجل بحساب الأدمن الموجود في بيانات اللاب. أفتح Network، وأختار صورة PNG أو JPEG صغيرة، وأحدد المنتج رقم 3 لو موجود في نسختي، وبعدها أضغط Upload image.

الـ Request اللي الدرس بيعرضه:

```http
POST /api/admin/products/3/image HTTP/1.1
Host: localhost:8000
Content-Type: multipart/form-data; boundary=example-boundary
X-CSRF-Token: [redacted]
Cookie: session_id=[redacted]

--example-boundary
Content-Disposition: form-data; name="image"; filename="product.png"
Content-Type: image/png

[binary bytes]
--example-boundary--
```

ده تمثيل مبسط للطلب، مش نسخة حرفية من Network. قيمة الـ boundary والـ credentials بتختلف في كل تجربة.

مجرد اختيار الملف من File Picker مش معناه إنه اترفع. في التطبيق ده الإرسال بيحصل عند الضغط على Upload image. لازم أشوف الطلب نفسه عشان أثبت ده.

## 3. الفرق بين JSON وMultipart

الـ JSON مناسب للبيانات المنظمة زي رقم المنتج والكمية، لكن الـ multipart/form-data بيسمح بإرسال أجزاء مختلفة في نفس الـ body، منها حقول نصية وملفات binary.

الـ boundary عبارة عن فاصل بين الأجزاء، ولازم القيمة الموجودة في الـ Content-Type تطابق الفواصل اللي في الـ body. كل جزء ممكن يكون ليه headers خاصة بيه، زي Content-Disposition وContent-Type.

الكود اللي في الدرس من `frontend/operations.js`:

```javascript
const upload = new FormData();
upload.append('image', form.image.files[0]);
```

لما أبعت الـ FormData باستخدام fetch، المتصفح بيجهز الـ multipart body والـ boundary. عشان كده مش محتاج أكتب Content-Type يدويًا؛ لو كتبته ناقص boundary ممكن السيرفر يعجز عن فصل الأجزاء.

من الناحية الأمنية، تغيير طريقة ترميز الـ body مش معناه إن شروط الـ Authentication أو Authorization أو CSRF اتلغت. الـ Multipart مجرد شكل لنقل البيانات، مش آلية حماية.

## 4. اسم الملف مش محتوى الملف

لو المستخدم رفع ملف اسمه `product.png`، الاسم لوحده مش دليل إن المحتوى صورة PNG. عندي كذا معلومة لازم أفصل بينهم:

- اسم الملف اللي الـ Client اختاره.
- الامتداد الموجود في الاسم.
- نوع المحتوى المعلن داخل الـ multipart part.
- الـ bytes اللي وصلت بالفعل.
- الـ format اللي مكتبة قراءة الصور قدرت تتعرف عليه.

أول تلات معلومات عبارة عن claims جاية من الـ Client. النوع الحقيقي لازم التطبيق يتحقق منه من المحتوى نفسه. وحتى اكتشاف النوع مش كفاية لو الملف تالف أو مش قابل للمعالجة بأمان.

في Acme Shop، الـ handler بياخد الملف من `request.files` ويمرره إلى `normalized_image` في `backend/image_store.py`. التطبيق بيستخدم Pillow لقراءة الصورة، والدرس بيحدد الشروط دي:

- محتوى PNG أو JPEG قابل للقراءة.
- حجم المدخل بحد أقصى 2 MiB (2,097,152 bytes).
- عدد pixels بحد أقصى 4 مليون.

```python
if original.format not in {"PNG", "JPEG"}:
    raise UnsupportedMediaType("a PNG or JPEG image is required")
```

المقتطف ده بيبين شرط النوع بس، مش كل كود التحقق. ماينفعش أستنتج منه لوحده ترتيب فحص الحجم والأبعاد أو طريقة التعامل مع كل Exceptions.

### ليه فيه حد للحجم وحد للـ Pixels؟

الملف المضغوط ممكن يكون حجمه صغير جدًا، لكن لما مكتبة الصور تفكه يحتاج Memory كبيرة. الحجم على القرص مش هو تكلفة المعالجة في الذاكرة. عشان كده الـ byte limit والـ pixel limit بيحموا موارد مختلفة.

لو صورة أبعادها 2000 × 2000 يبقى فيها 4 مليون pixel. لو اتحولت في الذاكرة إلى RGBA، البيانات الخام وحدها ممكن تحتاج حوالي 16 مليون byte، غير تكلفة المكتبة والنسخ الإضافية.

ده الأساس لفهم مخاطر Resource Exhaustion وDecompression Bombs، لكن مش معنى إن فيه حد للحجم إن استهلاك الموارد كله بقى مضمون.

### الفرق بين File Picker وServer-side Validation

خاصية `accept` في الـ HTML بتساعد المستخدم يختار النوع المطلوب، لكنها مش Security Boundary. القرار الحقيقي موجود على السيرفر.

في اللاب أقدر أقارن نفس الصورة باسمين مختلفين، وأقارنها بملف GIF عادي غير مدعوم. الهدف إني أعرف هل القرار مبني على الاسم ولا المحتوى، من غير ما أستخدم ملفات مؤذية.

## 5. إعادة بناء الصورة — Image Normalization

التطبيق مش بيحفظ بالضرورة نفس الـ bytes اللي استقبلها؛ بيقرأ الصورة ويكتب نسخة جديدة منها. في المثال الناتج PNG.

بالتالي اختلاف الـ file size أو الـ hash بين الملف المرفوع والملف اللي نزلته بعد الرفع مش دليل إن التخزين حصل فيه تلف. ممكن يكون نتيجة الـ re-encoding المقصود.

إعادة الترميز بتقلل مساحة الثقة في المحتوى الأصلي، لكنها مش ضمان إن كل مخاطر معالجة الصور اختفت. الـ Decoder نفسه بيتعامل مع مدخل غير موثوق، ولازم يكون محدث ومحدود الموارد. كمان إزالة كل Metadata محتاجة تحقق منفصل؛ مش كل عملية إعادة ترميز بتضمنها.

رد الرفع في الدرس كان `201 Created`:

```json
{
  "id": 8,
  "size_bytes": 132,
  "url": "/api/images/8"
}
```

الرقم 8 والحجم 132 أمثلة من تشغيل الكورس، مش قيم ثابتة. الـ size_bytes هنا حجم النسخة الناتجة اللي اتخزنت، والـ URL هو عنوان HTTP لاسترجاعها، مش مسار الملف على الجهاز.

## 6. الفرق بين الـ Bytes والـ Metadata

التطبيق بيخزن الصورة تحت `/app/uploads` داخل بيئة تشغيله، وبيكتب صف في جدول `product_images` يحتوي على بيانات الربط زي:

- رقم الصورة `id`.
- رقم المنتج `product_id`.
- اسم التخزين `stored_name`.
- حجم النسخة المخزنة `size_bytes`.

الاسم اللي بيتخزن بيختاره التطبيق، والدرس بيعرض اسم مكون من 32 خانة وبعدها `.png`. مش هفترض نوع مولد الأسماء من شكلها بس. المهم إن اسم الـ Client مش بيتستخدم مباشرة كاسم التخزين في التصميم المعروض.

أقدر أشوف الـ Metadata من داخل اللاب، باستخدام حساب قاعدة البيانات التدريبي الموجود في الكورس:

```bash
docker compose exec -T db mysql -uacme -pacmepass acme -e \
  "SELECT id, product_id, stored_name, size_bytes FROM product_images ORDER BY id DESC LIMIT 1;"
```

الأمر ده قراءة فقط داخل اللاب. تمرير كلمة السر في command line ممكن يظهرها في history أو process information؛ في نظام حقيقي أستخدم وسيلة إدارة credentials مناسبة.

الصف اللي بيرجع مش شايل محتوى الصورة نفسه. هو Reference بيوصلني للملف. لو رفعت نفس الصورة مرتين، الدرس بيبين إن التطبيق بينشئ أسماء وصفوف جديدة بدل الاستبدال لمجرد تطابق اسم الملف الأصلي.

### التلات معرفات اللي لازم مخلطش بينهم

رقم المنتج بيمثل المنتج اللي الصورة مرتبطة بيه. رقم الصورة بيمثل صف الصورة وبيظهر في الـ URL. اسم التخزين بيمثل مكان الوصول للـ bytes جوه الـ Storage.

لو الرابط `/api/images/8`، مش معنى ده إن الصورة اسمها `8.png` ولا إن رقم المنتج 8. الـ handler هو اللي بيترجم المرجع لمكان التخزين.

## 7. صلاحية الرفع غير صلاحية القراءة

رفع صورة منتج في Acme Shop عملية إدارية. لكن مشاهدة صورة المنتج متاحة للزوار بشكل مقصود.

```bash
# Replace 8 with the ID returned by your own lab upload
curl -sS -D - -o /dev/null http://localhost:8000/api/images/8
```

الرد اللي الدرس عرضه:

```http
HTTP/1.1 200 OK
Content-Type: image/png
Content-Length: 132
```

الأمر مش بيبعت Session Cookie، ومع ذلك الصورة بترجع. دي مش IDOR تلقائيًا لأن الـ Resource مصمم إنه Public.

لو نفس التصميم بيخدم فواتير أو مستندات خاصة، لازم أفحص صلاحية القراءة بشكل مستقل. امتلاك ID أو URL أو اسم عشوائي مش بديل تلقائي عن الـ Authorization.

الـ Pentester لازم يحدد الـ intended access policy الأول. السؤال مش هل قدرت أفتح الملف؟ السؤال هل الحساب أو الزائر ده كان المفروض يقدر يفتحه؟

## 8. عمر الملف — Persistence

في الوحدة الرابعة فرقت بين Request State وProcess State وPersistent State. هنا نفس الفكرة بتمتد للملفات.

قبل ما أعمل restart للـ web process، أتوقع إن الصورة تفضل موجودة لأن الـ bytes متخزنة في uploads والـ Metadata في MySQL.

```bash
docker compose restart web
```

بعد رجوع الخدمة، أطلب نفس الرابط باستخدام curl أو أعطل الـ Browser Cache وأعيد الطلب. لو رجع 200 والصورة موجودة، ده دليل إنها متاحة بعد إعادة التشغيل، مش مجرد نسخة قديمة في المتصفح.

الاختبار ده لوحده مش بيثبت إن الملف هيفضل بعد حذف الـ Container أو حذف الـ Volume. عشان أفهم دورة حياته بالكامل أراجع إعدادات الـ Compose والـ mounts. الدرس بيذكر إن uploads عبارة عن Storage مستمر مرتبط ببيئة التشغيل.

### حدود الـ Transaction بين الـ Database والـ Filesystem

لو التطبيق كتب الملف وبعدها كتابة الـ Metadata فشلت، ممكن يبقى عندي ملف مالوش صف مرتبط بيه: Orphan File.

ولو الصف موجود والملف اتمسح أو التخزين فشل، يبقى عندي Reference بيشير لمحتوى مش موجود.

الـ MySQL ROLLBACK مش بيرجع كتابة ملف على الـ Filesystem تلقائيًا. حتى لو التطبيق بيحاول يعمل cleanup عند الفشل، توقف مفاجئ بين الخطوتين ممكن يسيب حالة غير متناسقة.

في تصميم أكبر ممكن أحتاج cleanup/reconciliation أو آلية تنسيق بين الكتابتين. وبرضه Backup للـ Database لوحدها مش بالضرورة Backup كامل للصور.

### الفرق بين Filesystem وObject Storage

في الـ Filesystem عندي path داخل نظام الملفات. في الـ Object Storage عندي bucket/container وobject key وبوصل للمحتوى من خلال API. في الحالتين الـ Database ممكن تحتفظ بالمرجع بدل الـ bytes.

مكان التخزين وشكل الوصول ليه مختلفين، لكن أسئلة الصلاحيات والـ consistency ودورة حياة المحتوى لسه موجودة.

## 9. التطبيق لما يبقى Client لخدمة تانية

كلمة Server وClient مش وصف ثابت للجهاز. هي وصف للدور في اتصال معين. Acme Shop هو Server بالنسبة للمتصفح، لكنه Client بالنسبة لخدمة Delivery.

```mermaid
sequenceDiagram
 participant B as Browser
 participant S as Acme Shop
 participant D as Delivery service
 B->>S: GET /api/delivery-quote?zone=cairo
 S->>D: GET /quote?zone=cairo
 D-->>S: JSON quote
 Note over S: Validate response
 S-->>B: Validated JSON
```

المتصفح مش لازم يعرف عنوان خدمة التوصيل، ومش هو اللي بيعمل الاتصال الداخلي. في اللاب الخدمة التانية process مستقلة بتستقبل HTTP وترد بأسعار ثابتة، مش شركة شحن حقيقية.

لما أختار cairo في Delivery quote، الطلب الظاهر في Network هو:

```http
GET /api/delivery-quote?zone=cairo
```

ورد التطبيق في الدرس:

```json
{"currency":"EGP","fee":25,"zone":"cairo"}
```

الرد ده مش دليل لوحده إن التطبيق حسب السعر داخليًا أو اتصل بخدمة تانية. عشان أثبت المسار الداخلي محتاج أراجع الكود والـ Logs.

## 10. قراءة كود الـ Outbound Request

في `backend/delivery_client.py` الدرس بيعرض الدالة دي:

```python
def delivery_quote(zone, request_id):
    try:
        with requests.Session() as client:
            client.trust_env = False
            response = client.get(
                DELIVERY_URL, params={"zone": zone},
                headers={"X-Request-ID": request_id},
                timeout=(2, 2), allow_redirects=False,
            )
        return checked_quote(response, zone)
    except requests.exceptions.Timeout as error:
        raise DeliveryError("delivery timed out", 504) from error
    except requests.exceptions.RequestException as error:
        raise DeliveryError("delivery unavailable", 502) from error
    finally:
        logging.info("[%s] outbound delivery zone=%s", request_id, zone)
```

عنوان الخدمة في اللاب هو `http://delivery:8001/quote`. اسم delivery بيتحل جوه شبكة التطبيق، مش لازم يبقى متاح للمتصفح أو منشور على الإنترنت.

كل اختيار في الدالة له وظيفة:

- استخدام `params` عشان المكتبة ترمز قيمة الـ zone كـ query parameter بدل تركيب الرابط يدويًا.
- استخدام `timeout=(2, 2)` عشان يحدد connect timeout وread timeout بالثواني. ده مش deadline مضمون للرحلة كلها؛ الـ read timeout بيتعلق بفترات انتظار البيانات، ومراحل الاتصال نفسها ممكن يكون ليها تفاصيل إضافية.
- استخدام `allow_redirects=False` عشان المكتبة متتبعش Redirect تلقائي لوجهة جديدة.
- استخدام `trust_env=False` عشان المكتبة متعتمدش على إعدادات البيئة زي proxies في المسار ده. مش معناه إن كل مخاطر الشبكة اتقفلت.
- تمرير `X-Request-ID` عشان أربط الطلب الداخلي بالطلب الأصلي.
- استخدام `finally` لتسجيل المحاولة سواء نجحت أو فشلت. ظهور السطر ده لوحده مش إثبات إن الخدمة استلمت الطلب؛ محتاج Log من الطرف التاني.

الـ Session هنا في Python requests هي HTTP client session، مش Session تسجيل دخول المستخدم. الكود مش بينسخ Browser Cookies أو password المستخدم لخدمة التوصيل. مهم أفرق بين المصطلحين رغم إن اسمهم واحد.

## 11. الرد من خدمة تانية برضه Untrusted Input

كون الخدمة داخلية أو مملوكة لنفس الشركة مش دليل إن ردها دايمًا صالح. ممكن يحصل Bug أو Version mismatch أو عطل أو اختراق أو اختلاف في الـ Contract.

الدالة `checked_quote` بتتحقق من الرد قبل ما ترجعه:

```python
def checked_quote(response, zone):
    if response.status_code != 200:
        raise DeliveryError("invalid delivery response", 502)
    try:
        quote = response.json()
    except requests.exceptions.JSONDecodeError as error:
        raise DeliveryError("invalid delivery response", 502) from error
    if not isinstance(quote, dict) or quote.get("zone") != zone:
        raise DeliveryError("invalid delivery response", 502)
    fee = quote.get("fee")
    if type(fee) is not int or not 0 <= fee <= 10000 or quote.get("currency") != "EGP":
        raise DeliveryError("invalid delivery response", 502)
    return {"zone": zone, "fee": fee, "currency": "EGP"}
```

التحقق هنا على كذا مستوى: Status صحيح، Body قابل للقراءة كـ JSON، شكل البيانات object، المنطقة مطابقة للطلب، الرسوم integer في نطاق محدد، والعملة EGP.

استخدام `type(fee) is int` مقصود في Python عشان الـ bool مش يعدي باعتباره integer زي ما ممكن يحصل مع `isinstance(fee, int)`.

وفي الآخر الدالة بتبني object جديد من الحقول المطلوبة، بدل ما تمرر رد الخدمة كله للمتصفح.

دي نقطة مهمة في الـ Business Logic: حتى لو الـ JSON صحيح تقنيًا، ممكن يكون غلط بالنسبة لقواعد الشغل. سعر بالسالب أو عملة مختلفة أو سعر لمنطقة تانية مش لازم يتقبل لمجرد إن الرد 200.

مع ذلك الـ validation دي مش إثبات إن السعر اقتصاديًا صحيح أو إن هوية الخدمة موثوقة؛ ده محتاج ضمانات إضافية حسب التصميم.

## 12. حدود الـ Browser والـ Server-side Requests

في الوحدة التالتة شفت إن الـ Same-Origin Policy والـ CORS بيتطبقوا داخل المتصفح. لما Python يبعت Request، مفيش Browser بيطبق عليه CORS. عدم وجود Access-Control-Allow-Origin مش هيمنع requests من قراءة الرد.

لكن ده مش معناه إن السيرفر عنده صلاحية مطلقة للوصول لأي مكان. لسه محتاج network reachability وDNS واتصال شغال، وممكن الخدمة تطلب credentials. ولو HTTPS لازم يتحقق من شهادة الطرف التاني بالشكل المناسب.

### الأساس التقني لفهم SSRF

في Acme Shop، عنوان خدمة التوصيل محدد في إعدادات التطبيق، والمستخدم بيختار zone من قيم محددة. فيه فرق بين إن المستخدم يتحكم في قيمة بيانات بتتبعت لخدمة معروفة، وبين إنه يتحكم في عنوان الوجهة نفسها.

لو تصميم تاني سمح للمستخدم يحدد وجهة اتصال السيرفر من غير قيود مناسبة، ممكن يظهر خطر Server-Side Request Forgery (SSRF). السيرفر ممكن تكون عنده network privileges مختلفة عن المستخدم. ده سبب أهمية مراجعة مصدر الـ URL والـ redirects والـ DNS والـ network policies.

وجود outbound request مش ثغرة في حد ذاته، وعدم اتباع redirects مش ضمان كامل ضد SSRF. المطلوب مني أحدد هل فيه تحكم فعلي في الوجهة وهل بيؤدي لتجاوز سياسة وصول، مش أحكم من مجرد اسم التقنية. في الوحدة دي مفيش دليل على وجود SSRF في Acme Shop.

## 13. تتبع الطلب بين الخدمات — Request Correlation

في اللاب أغير المنطقة من cairo إلى alexandria. أتوقع نفس endpoint وقيمة zone مختلفة، والسعر يتغير من 25 إلى 40 حسب مثال الدرس.

```bash
docker compose logs --tail=20 web delivery
```

أراجع الـ Network وأقارن `X-Request-ID` في رد Shop بالرقم الموجود في logs الخاصة بالـ web والـ delivery. أدور على outbound delivery zone=alexandria وعلى وصول GET /quote للخدمة.

المتصفح بيوريني المسار اللي بدأ منه، والـ logs بتوريني الأجزاء الداخلية. مفيش أداة واحدة بتشوف كل الرحلة تلقائيًا في المثال ده.

الـ Request ID وسيلة correlation مش credential، ومش دليل على الهوية أو الصلاحيات. كمان لازم أراعي إن الـ logs ممكن تكون ناقصة أو مخزنة في مكان تاني، وممنوع أعرض credentials فيها.

## 14. فشل الـ Dependency — الفرق بين 502 و504

خدمة Delivery تعتبر Dependency لمسار تسعير الشحن، مش بالضرورة لكل التطبيق.

قبل التجربة أتوقع إن عرض المنتجات يفضل شغال لأن المسار ده بيعتمد على MySQL، بينما تسعير التوصيل يفشل لما خدمة delivery تتوقف.

```bash
# Only inside the local acme-shop lab
docker compose stop delivery
```

أعيد Get quote من صفحة operations بنفس الجلسة، وأقارن بطلب المنتجات:

```bash
curl -sS -i http://localhost:8000/api/products
```

المتوقع طبقًا للدرس إن تسعير الشحن يرجع 502 مع `delivery unavailable`، بينما المنتجات ترجع 200. لو طلب التسعير محتاج جلسة، أستخدم جلسة اللاب الموجودة بدل ما أخلط فشل الهوية بفشل الخدمة.

الـ 502 هنا معناه إن التطبيق معرفش يحصل على رد صالح من الـ dependency؛ والـ 504 في كود اللاب معناه إن الاتصال وصل لحالة Timeout. الفرق مش مجرد رقمين في عيلة 5xx، ده بيساعدني أحدد نوع الفشل.

وقف الخدمة مش اختبار مثبت لحالة read timeout. ممكن الاتصال يترفض بسرعة أو الاسم ميعدش متاح. لاختبار 504 بشكل منفصل محتاج بيئة تدريب بتسمح بمحاكاة التأخير بشكل متحكم فيه؛ الصور مش بتعرض تجربة التأخير نفسها.

بعد التجربة أرجع الخدمة:

```bash
docker compose start delivery
```

أستنى جاهزيتها وأكرر التسعير. المتوقع يرجع 200 مرة تانية. طلب التسعير في اللاب مش بيكتب order ومش بيخصم stock، فمش المفروض أحتاج أصلح بيانات الطلبات بسبب مجرد إعادة الخدمة.

## 15. الربط بالثغرات — ملاحظات إضافية للمذاكرة

الجزء ده توسع أمني على الدروس، مش قائمة بثغرات مثبتة في اللاب.

### File Upload Vulnerabilities

المشكلة بتحصل لما التطبيق يفشل في تحديد نوع الملف أو مكانه أو طريقة تقديمه أو مين مسموح له يستخدمه. التأثير ممكن يمتد من استهلاك الموارد لحد تنفيذ محتوى غير مقصود، حسب بيئة التخزين والمعالجة والتقديم.

### Path Traversal

لو اسم أو مسار الملف متأثر بمدخل المستخدم، لازم أفهم إزاي التطبيق بيحدد مكان القراءة والكتابة النهائي. اختيار stored_name من السيرفر في المثال بيقلل الاعتماد على اسم العميل، لكنه مش إثبات لكل مسارات الملفات في التطبيق.

### Broken Access Control

كل عملية Upload وRead وReplace وDelete ليها access policy محتملة مختلفة. نجاح قراءة صورة عامة مش معناه إن التعديل عليها متاح، ونجاح التحقق من صلاحيات الرفع مش ضمان لصلاحيات القراءة في تطبيق فيه ملفات خاصة.

### SSRF وUnsafe Consumption of APIs

الـ SSRF متعلق بوجهة الاتصال اللي السيرفر بيعمله، بينما Unsafe Consumption متعلق بالثقة الزائدة في البيانات اللي الخدمة بترجعها. ممكن التطبيق يختار عنوان صحيح لكن يقبل رد غلط. وممكن يتحقق من الرد كويس لكن يختار عنوان غير مسموح. الاتنين أسئلة منفصلة.

### Availability وBusiness Logic

لو خدمة خارجية اتأخرت أو فشلت، إيه اللي يحصل للعملية الأصلية؟ هل التطبيق بيرفض العملية بوضوح؟ هل ممكن يسجل جزء منها بس؟ هل بيحسب قيمة افتراضية غير صحيحة؟ في المثال تسعير الشحن عملية قراءة، لكن لو كانت عملية دفع أو حجز، التكرار والـ partial failure ليهم آثار أكبر ومحتاجين تصميم مختلف.

## 16. خطة تطبيق عملي داخل Acme Shop

### تجربة 1 — تتبع رفع الملف

- [ ] أختار صورة صغيرة بحساب الأدمن وأراقب Network قبل وبعد الضغط على Upload.
- [ ] أسجل الـ method والـ path والـ Content-Type واسم multipart field.
- [ ] أسجل status وimage ID والحجم الناتج، مع إخفاء قيم الـ cookies والـ tokens.
- [ ] أقارن صورة سليمة باسمين مختلفين وملف GIF غير مدعوم، وأسجل الرد الفعلي.

### تجربة 2 — تتبع التخزين والقراءة

- [ ] أقارن image ID وproduct ID وstored_name من صف الـ Database.
- [ ] أطلب رابط الصورة من غير Session وأفسر ليه القراءة العامة مقصودة.
- [ ] أعمل restart للـ web وأعيد القراءة مع استبعاد Browser Cache.
- [ ] أراجع إعدادات التخزين من غير حذف volumes أو بيانات.

### تجربة 3 — تتبع الاتصال الداخلي

- [ ] أطلب سعر cairo ثم alexandria وأسجل الفرق في الـ query والـ response.
- [ ] أربط X-Request-ID بالـ logs الخاصة بالخدمتين.
- [ ] أوقف delivery داخل اللاب وأقارن تسعير الشحن بعرض المنتجات.
- [ ] أرجع الخدمة وأتأكد إن المسار رجع يشتغل.

## 17. قالب تسجيل التجربة في Obsidian

### التوقع — Predict

إيه اللي المفروض يحصل وليه؟ وإيه الطبقة اللي هتاخد القرار؟

### الملاحظة — Observed

أسجل الـ Request والـ Response والـ relevant logs والـ state قبل وبعد، وأخفي القيم الحساسة.

### التفسير — Why

أربط النتيجة بالـ handler أو إعداد التخزين أو الـ dependency، وأفرق بين دليل مباشر واستنتاج.

### التغيير — Changed

أغير متغير واحد في كل تجربة عشان أعرف السبب الحقيقي، وبعد التجربة أرجع البيئة لحالتها الطبيعية لما يكون مطلوب.

### الزاوية الهجومية — Attacker Angle

أحدد الـ untrusted input والـ trust boundary والقرار المفروض يحميه، وأحدد إيه الدليل اللي هيخليني أقول إن فيه مخالفة للسياسة فعلًا.

### الأسئلة — Questions

إيه اللي لسه معرفوش؟ هل محتاج أشوف كود إضافي أو أراجع configuration أو أجرب سيناريو منفصل؟

## 18. أسئلة لازم أقدر أجاوب عليها من غير المذكرة

1. ليه اسم الملف وContent-Type اللي جاي من المستخدم مش دليل كافي على نوع الملف؟
2. ليه FormData محتاج boundary وليه المتصفح هو اللي بيحددها؟
3. إيه الفرق بين الحد الأقصى للـ bytes والـ pixels؟
4. ليه الصورة بعد إعادة الترميز ممكن تختلف عن الأصل؟
5. إيه الفرق بين product ID وimage ID وstored_name؟
6. إزاي أثبت إن الصورة لسه موجودة بعد restart من غير ما الـ cache يضللني؟
7. ليه الـ Database rollback مش كفاية لإلغاء كتابة ملف؟
8. ليه قراءة صورة منتج من غير login مش بالضرورة IDOR؟
9. إمتى الـ Backend بيبقى HTTP Client؟
10. ليه CORS مش بيتطبق على Python requests؟
11. ليه لازم أتحقق من رد خدمة داخلية حتى لو رجعت 200؟
12. إيه الفرق بين connect timeout وread timeout وليه مش بالضرورة مجموعهم مدة الطلب الكاملة؟
13. إيه الفرق بين 502 و504 في كود اللاب؟
14. إزاي أربط الطلب الأصلي بالـ outbound request باستخدام الأدلة؟
15. إيه الفرق بين التحكم في query parameter والتحكم في وجهة الاتصال؟

## 19. الخلاصة اللي هفتكرها

أنا مش بختبر الـ HTTP endpoint لوحده. أنا بتتبع البيانات من لحظة دخولها لحد ما تتخزن أو تتبعت لخدمة تانية أو ترجع للمستخدم. كل انتقال فيه مسؤولية جديدة وحدود ثقة مختلفة.

في الملفات، الاسم مش حقيقة والمحتوى لازم يتفحص، والرفع مش زي القراءة، والـ Metadata مش هي الـ bytes.

في الخدمات الخارجية، السيرفر ممكن يبقى Client، والرد من خدمة تانية برضه input لازم يتفحص. قواعد المتصفح مش بتحكم الاتصال الداخلي، ونجاح HTTP مش معناه صحة الـ Business Logic.

لو قدرت أشرح الرحلتين وأثبتهم من Network والـ logs والكود والـ storage، يبقى أنا فاهم الوحدة بدل ما أكون حافظ أسماء ثغرات.

---

المصدر الأساسي: السبع صور الخاصة بالوحدة السادسة، من 4:01:53 إلى 4:03:01. الأمثلة العملية تخص اللاب المحلي المصرح به. مفيش Assessment مستقل لـ Nile Support ظاهر في الصور دي، فمضفتش مهمة ونسبتها للكورس. التوسعات الأمنية ملاحظات للفهم وليست نتائج اكتشاف ثغرات أو تنفيذ فعلي.
