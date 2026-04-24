# SmartDash v2.0 — لوحة قيادة ذكية لأندرويد

تطبيق لوحة قيادة رقمية احترافي لسيارات Android، مبني بـ Kotlin خالص مع كود نظيف ومنظم.

---

## هيكل المشروع

```
SmartDash/
├── app/
│   ├── build.gradle
│   ├── proguard-rules.pro
│   └── src/main/
│       ├── AndroidManifest.xml
│       └── java/com/smartdash/
│           ├── VehicleData.kt          ← نماذج البيانات
│           ├── DataManager.kt          ← مدير البيانات المركزي
│           ├── VehicleDataSource.kt    ← مصادر البيانات (OBD2 / WiFi / محاكاة)
│           ├── GaugeViews.kt           ← عناصر العداد المخصصة
│           ├── DashboardService.kt     ← خدمة الخلفية والـ Overlay
│           ├── MainActivity.kt         ← النشاط الرئيسي
│           ├── BootReceiver.kt         ← تشغيل تلقائي عند الإقلاع
│           ├── SecurityManager.kt      ← نظام الترخيص
│           └── UpdateManager.kt        ← مدير التحديثات
├── build.gradle
└── settings.gradle
```

---

## المميزات الرئيسية

### عدادات متعددة
- `SpeedometerView` — عداد سرعة دائري مع gradient ديناميكي وإبرة متحركة
- `SemiCircleGaugeView` — عداد نصف دائري للـ RPM والـ Boost وغيرها
- `LinearGaugeView` — عداد شريطي للوقود ودرجة الحرارة

### مصادر البيانات
| المصدر | الكلاس | الاستخدام |
|--------|--------|-----------|
| OBD2 Bluetooth | `OBD2BluetoothSource` | الاتصال بـ ELM327 عبر Bluetooth |
| WiFi/Network | `WiFiVehicleSource` | للأجهزة المدمجة في السيارة |
| محاكاة | `SimulatedDataSource` | للاختبار والعرض |

### الثيمات المتاحة
```kotlin
enum class DashTheme { RACING, OFFROAD, ECO, DIGITAL, CLASSIC }
```

---

## كيفية الاستخدام

### 1. إضافة مصدر البيانات

```kotlin
// OBD2 عبر Bluetooth
val source = OBD2BluetoothSource(deviceAddress = "00:1D:A5:XX:XX:XX")

// عبر WiFi
val source = WiFiVehicleSource(host = "192.168.1.100", port = 35000)

// محاكاة للاختبار
val source = SimulatedDataSource()
```

### 2. ربط البيانات

```kotlin
// في Activity أو Fragment
lifecycleScope.launch {
    dataManager.vehicleData.collect { data ->
        speedometerView.currentSpeed = data.speedKmh
        rpmGauge.currentValue = data.rpm.toFloat()
        fuelGauge.currentValue = data.fuelPercent
    }
}
```

### 3. استخدام العدادات في XML

```xml
<com.smartdash.SpeedometerView
    android:id="@+id/speedometer"
    android:layout_width="300dp"
    android:layout_height="300dp"
    app:maxSpeed="240"
    app:theme="racing" />

<com.smartdash.SemiCircleGaugeView
    android:id="@+id/rpmGauge"
    android:layout_width="match_parent"
    android:layout_height="150dp"
    app:label="RPM"
    app:maxValue="8000"
    app:redlineStart="0.875" />
```

### 4. الاشتراك في التنبيهات

```kotlin
lifecycleScope.launch {
    dataManager.alerts.collect { alert ->
        when (alert.type) {
            AlertType.ENGINE_TEMP_CRITICAL -> showCriticalAlert(alert.message)
            AlertType.FUEL_LOW -> showFuelWarning()
            AlertType.TPMS_WARNING -> showTpmsWarning()
            else -> showToast(alert.message)
        }
    }
}
```

### 5. تشغيل الخدمة

```kotlin
// تشغيل
DashboardService.start(context)

// إيقاف
DashboardService.stop(context)
```

---

## إعداد المشروع

### المتطلبات
- Android Studio Hedgehog أو أحدث
- Kotlin 1.9+
- Android SDK 26+ (Android 8.0)
- JDK 17

### خطوات البناء

```bash
# 1. استنساخ المشروع
git clone https://github.com/YOUR_REPO/SmartDash.git

# 2. فتح في Android Studio

# 3. مزامنة Gradle
./gradlew sync

# 4. بناء debug
./gradlew assembleDebug

# 5. بناء release
./gradlew assembleRelease
```

---

## هيكل البيانات

### VehicleData (بيانات السيارة)
```kotlin
data class VehicleData(
    val speedKmh: Float,        // السرعة km/h
    val rpm: Int,               // دورات المحرك
    val gear: Gear,             // الترس الحالي
    val engineTempC: Float,     // حرارة المحرك °C
    val oilTempC: Float,        // حرارة الزيت °C
    val fuelPercent: Float,     // الوقود %
    val boostBarPsi: Float,     // ضغط التوربو
    val powerKw: Float,         // القوة kW
    val torqueNm: Float,        // العزم Nm
    val batteryVolt: Float,     // جهد البطارية
    val tpms: TpmsData,         // ضغط الإطارات
    val gps: GpsData,           // بيانات GPS
    val engineRunning: Boolean  // المحرك يعمل؟
)
```

---

## بروتوكول OBD2 المدعوم

| PID | الوصف | الوحدة |
|-----|--------|--------|
| 010D | السرعة | km/h |
| 010C | RPM | rpm |
| 0105 | حرارة سائل التبريد | °C |
| 0111 | وضع الخانق | % |
| 012F | مستوى الوقود | % |
| 0142 | جهد وحدة التحكم | V |
| 0110 | تدفق الهواء MAF | g/s |

---

## تخصيص الثيم

```kotlin
// تغيير ثيم العداد
speedometerView.theme = DashTheme.OFFROAD

// تغيير الحد الأقصى
speedometerView.maxSpeed = 180f

// تغيير الوحدة
speedometerView.unit = "mph"
```

---

## الترخيص والأمان

يستخدم التطبيق نظام ترخيص مرتبط بـ VIN السيارة:

```kotlin
SecurityManager.getInstance(context).validateLicense(vin) { status, message ->
    when (status) {
        STATUS_VALID -> startDashboard()
        STATUS_TRIAL -> startTrialMode()
        STATUS_EXPIRED -> showRenewalScreen()
        STATUS_INVALID -> showPurchaseScreen()
    }
}
```

---

## التحسينات مقارنة بـ SmartSplit الأصلي

| الميزة | SmartSplit الأصلي | SmartDash v2.0 |
|--------|-----------------|----------------|
| الكود | مشوّه (obfuscated) | نظيف وموثق كامل |
| المعمارية | غير واضحة | DataManager + StateFlow |
| مصادر البيانات | Desay فقط | OBD2 + WiFi + محاكاة |
| العدادات | 20+ نوع مشتت | 3 أنواع قابلة للتخصيص |
| التنبيهات | غير موثقة | نظام تنبيه واضح ومصنّف |
| الثيمات | غير قابلة للتبديل | 5 ثيمات جاهزة |
| إعداد الـ VIN | مرتبط بسيرفر خارجي | قابل للتخصيص |
| ProGuard | يشوّه الكود | قواعد واضحة ومعقولة |
| الاختبار | لا يوجد | SimulatedDataSource جاهز |
| التوثيق | معدوم | توثيق KDoc كامل |

---

*SmartDash v2.0 — مبني بـ ❤ و Kotlin*
