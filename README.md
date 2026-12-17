# Лаб 15 — Git workflow, PR review, CI

F.CSA313 Программ хангамжийн чанарын баталгаа ба тест (2026 намар)

- **Овог нэр:** Бямбажавын Отгонсүх
- **Оюутны код:** B242270021
- **GitHub:** Oogii852
- **Гүйцэтгэсэн хэлбэр:** ганцаарчилсан (хамтрагчгүй) — Хэсэг 3-ын нөөц хувилбар: 1+ цагийн завсарлагатай өөрийн review + AI review

### Орчны хувилбар (`results/versions.txt`)

```text
openjdk version "25.0.5.1" 2026-11-17
OpenJDK Runtime Environment (build 25.0.5.1+2-1-26.04.1-Ubuntu)
OpenJDK 64-Bit Server VM (build 25.0.5.1+2-1-26.04.1-Ubuntu, mixed mode, sharing)
[1mApache Maven 3.9.12[m
Maven home: /usr/share/maven
Java version: 25.0.5.1, vendor: Ubuntu, runtime: /usr/lib/jvm/java-25-openjdk-amd64
Default locale: en_US, platform encoding: UTF-8
OS name: "linux", version: "7.0.0-48-generic", arch: "amd64", family: "unix"
```

## CI-ийн хаалганууд (`mvn -B verify`)

1. **Checkstyle** — кодын хэв маяг (`checkstyle.xml`), `validate` үе шатанд, зөрчил байвал шууд улаан
2. **Surefire** — нэгжийн тестүүд, `test` үе шатанд, нэг ч тест унавал улаан
3. **JaCoCo** — шугамын хамралт **80%-иас доош** бол `verify` үе шатанд улаан

## Хэсэг 1: Хамгаалагдсан main

`main` дээр ruleset `protect-main` (Enforcement: **Active**, Target: default branch `main`) тохируулсан:

- Require a pull request before merging — Required approvals: **0** (ганцаараа тул GitHub авторыг өөрийн PR-ыг approve хийлгэдэггүй)
- Require status checks to pass — **build** (GitHub Actions `ci` workflow-ийн job)
- Require branches to be up to date before merging — идэвхтэй (strict)
- Block force pushes — идэвхтэй
- Bypass list — **хоосон**

`main` руу шууд push хийхэд GitHub татгалзсан (`results/direct-push-rejected.txt`):

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: - Changes must be made through a pull request.
remote: - Required status check "build" is expected.
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

## Хэсэг 2-3: PR #1 — multiply, divide ба review

- PR #1: https://github.com/Oogii852/lab15-sqat/pull/1
- `multiply`, `divide` (b == 0 үед `IllegalArgumentException`), тестүүд — нийт **13** тест, `assertThrows` орсон (`results/mvn-verify-pr1.txt`).
- 1+ цаг завсарласны дараа өөрийн PR-аа `review-checklist.md`-ээр шалгаж 2 inline сэтгэгдэл бичсэн; AI-ийн review `review-ai.md`-д.

| Олдвор | Checklist-ийн чиглэл | Авторын хариу |
|---|---|---|
| R1: `divide(-7, 2)` нь -3 буцаадаг (0 руу таслах) ч Javadoc-д бичигдээгүй; сөрөг хуваагч `divide(7, -2)` тестгүй | 1. Зөв байдал, 3. Уншигдах байдал | **Зассан** (`441b23c`): Javadoc-д дүрмийг жишээтэй бичиж, `divideNegativeDivisorTruncatesTowardZero` тест нэмсэн |
| R2: `multiply(Integer.MAX_VALUE, 2)` int-ээс халина — `Math.multiplyExact` хэрэглэх үү? | 1. Зөв байдал (BVA) | **Няцаасан**: add/subtract ч халилт шалгадаггүй; ганц аргыг өөрчлөх нь API-г зөрчилдөөнтэй болгоно, халилтын бодлогыг тусдаа PR-аар (жижиг PR зарчим) |
| A1 (AI): `divide(Integer.MIN_VALUE, -1)` халилт | 1. Зөв байдал | **Няцаасан** (R2-тай ижил үндэслэл, бодит олдвор) |
| A2 (AI): сөрөг хуваагчийн тест алга | 2. Тестүүд | **Зассан** (R1-тэй хамт) |
| A3 (AI): Javadoc-д таслах дүрэм алга | 3. Уншигдах байдал | **Зассан** (R1-тэй давхцсан) |
| A4 (AI): exception мессеж дотоод мэдээлэл задруулна | 4. Аюулгүй байдал | **Няцаасан** — худал дохио, тогтмол текст |
| A5 (AI): аргуудыг `static` болгох | 5. Дизайн | **Няцаасан** — худал дохио, одоо байгаа API-г эвдэнэ |

PR #1 нь ногоон CI-тай **Squash and merge** хийгдсэн.

## Хэсэг 4: PR #2 — улаан CI-ийг зориуд үзэх

- PR #2: https://github.com/Oogii852/lab15-sqat/pull/2
- 3 commit: улаан (Checkstyle) → улаан (JaCoCo) → ногоон.

**1-р commit** — зориуд муу `Percent_Of` (`results/pr2-1-checkstyle.txt`):

```text
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[39,19] (naming) MethodName: Name 'Percent_Of' must match pattern '^[a-z][a-zA-Z0-9]*$'.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[40,9] (blocks) NeedBraces: 'if' construct must use '{}'s.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[41,17] (whitespace) WhitespaceAround: '*' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[41,17] (whitespace) WhitespaceAround: '*' is not preceded with whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[41,23] (whitespace) WhitespaceAround: '/' is not followed by whitespace.
[ERROR] src/main/java/mn/edu/must/sqat/Calculator.java:[41,23] (whitespace) WhitespaceAround: '/' is not preceded with whitespace.
[INFO] BUILD FAILURE
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-checkstyle-plugin:3.3.1:check (checkstyle-check) on project lab15-review-ci: You have 6 Checkstyle violations. -> [Help 1]
```

**2-р commit** — хэв маяг зассан, тест нэмээгүй (`results/pr2-2-coverage.txt`):

```text
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.169 s -- in mn.edu.must.sqat.CalculatorTest
[INFO] Tests run: 13, Failures: 0, Errors: 0, Skipped: 0
[WARNING] Rule violated for bundle lab15-review-ci: lines covered ratio is 0.70, but expected minimum is 0.80
[INFO] BUILD FAILURE
```

**3-р commit** — `percentOf`-д b == 0 салааг оролцуулсан 3 тест нэмсний дараа ногоон (`results/pr2-3-green.txt`):

```text
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.163 s -- in mn.edu.must.sqat.CalculatorTest
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0
[INFO] All coverage checks have been met.
[INFO] BUILD SUCCESS
```

**Яагаад эхний логт JaCoCo гараагүй вэ?** Maven-ий default lifecycle нь `validate → compile → test → package → verify` дарааллаар үе шатуудыг гүйцэтгэдэг бөгөөд аль нэг нь унавал дараагийнх нь ажиллахгүй. Checkstyle-ийн `check` goal нь хамгийн эхний `validate` үе шатанд холбогдсон тул 6 зөрчил илрэхэд build тэр дороо зогссон. JaCoCo-гийн `check` нь `verify` үе шатанд холбогдсон тул тест ч, хамралтын шалгалт ч ажиллах хүртэл хүрээгүй — 2-р commit-д хэв маяг засагдсаны дараа л 3-р хаалга харагдсан.

## Дүгнэлт

Review-ээр CI барьж чадахгүй зүйлийг олсон: `divide`-ын 0 руу таслах зан төлөв баримтжуулагдаагүй, сөрөг хуваагчийн тест дутуу, int-ийн халилтын бодлого тодорхойгүй зэрэг нь бүгд Checkstyle, тест, хамралтыг давсан ч утгын хувьд асуудалтай зүйлс байв. Харин CI нь хүн анзаарахгүй өнгөрөх механик алдааг — нэршил, `{}`-гүй if, операторын зай, 70%-ийн хамралтыг — секундын дотор, ямар ч ядаргаагүйгээр барьж merge-ийг түгжсэн. Хамралт 100% байсан ч сөрөг хуваагчийн тохиолдол тестгүй байсан нь хамралт тестийн чанарын баталгаа биш гэдгийг дахин харуулсан. PR-ууд жижиг (тус бүр 100 мөр хүрэхгүй) байсан тул review хийхэд хурдан, сэтгэгдэл бүр тодорхой мөр дээр төвлөрч, Лекц 15-ын "жижиг PR, түргэн эргэлт" зарчим өөрийн туршлагаар батлагдсан. Улаан CI-ийн логийг уншиж аль хаалга унасныг олох нь Maven-ий lifecycle-ийг ойлгоход ихээхэн тусалсан. Ганцаараа ажиллахад өөрийн кодыг завсарлагын дараа шалгасан ч хамтрагчийн шинэ нүдийг бүрэн орлохгүй гэдгийг мэдэрсэн. Иймд курсын төслүүддээ хамгаалагдсан main, PR, ногоон CI-ийг заавал хэрэглэж, боломжтой бол хамтрагчаар review хийлгэнэ.

## Нэмэлт: AI ба хүний review-ийн харьцуулалт

AI 5 олдвор гаргаснаас 2 нь (A4 аюулгүй байдал, A5 static болгох) худал дохио буюу 40% байсан нь Лекц 15-д дурдсан ~25%-иас өндөр боловч түүвэр маш жижиг тул ойролцоо гэж үзэж болно. Хүний (өөрийн) review 2 олдвор гаргаж хоёулаа бодит байсан бол AI нэмэлтээр сөрөг хуваагчийн тест ба `MIN_VALUE / -1` халилтыг олсон. Хоёулаа таслах дүрмийн баримтжуулалтыг олсон нь хамгийн тодорхой асуудал байсныг харуулна. AI нь checklist-ийн бүх чиглэлийг механикаар хамарч өргөн хүрээг хурдан шүүдэг бол хүн төслийн хүрээ, API-ийн нийцтэй байдлыг харгалзаж аль олдворыг хүлээн авах, няцаахыг шийддэг. Иймд AI-г эхний шүүлтүүр болгож, эцсийн шийдвэрийг хүн гаргах нь үр дүнтэй.

## Локал ажиллуулах

```bash
mvn -B verify
```
