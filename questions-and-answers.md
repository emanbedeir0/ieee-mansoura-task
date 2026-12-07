## Q-1

**1-What is the difference between mean, median, and mode? When would you prefer the median over the mean?**

* **mean:** المتوسط ومش بيحتاج ان البيانات تكون مترتبه وغير صالح للبيانات `nominal`
* **median:** القيمه اللى بتقع فى منتصف البيانات ولازم تكون البيانات مترتبه سواء تصاعدى او تنازلى
* **mode:** القيمه الاكثر تكرارا ومش بيحتاج ترتيب وصالح للبيانات `nominal`

بنفضل ال `median` عن ال `mean` فى حالات زى ان فيه `extreme value` لان ال `median` مش بيتاثر بالقيم دى بنفس درجه تاثر `mean` و كمان لما يكون توزيع البيانات `skewed` لانه بيدينا تمثيل افضل لمركز البيانات .


**2-What are variance and standard deviation, and what is the difference between them?**

* ال `variance` بيقول لنا مدى تشتت البيانات دى عن المتوسط يعنى هل هيا القيم قريبه من بعضها ومن المتوسط ولا متباعده عنه
* وال `standard deviation` هو مقياس للتشتت بردو لكن بيوضح لنا مدى ابتعاد القيم عن المتوسط بشكل اسهل فى الفهم
* والفرق بينهم اننا فى ال `variance` بنحسبه عن طريق تربيع الفروق بين القيم والمتوسط اما ال `standard deviation` عباره عن الجذر التربيعى لل `variance` وبالتالى بيكون اسهل فى التفسير

---

**3-What is the difference between left and right skewness of the data?**

* **Left skewness:**  الذيل ممتد ناحية الشمال يعني ناحية القيم الصغيرة ومعظم البيانات بتكون متمركزة ناحية اليمين
* **Right skewness (positive):** بيكون الذيل ممتد ناحية اليمين يعني ناحية القيم الكبيرة ومعظم البيانات بتكون متمركزة ناحية الشمال

---

**What is the difference between correlation and causation?**

* **Correlation:** هو وجود علاقة بين متغيرين بمعنى أن التغير في أحد المتغيرات بيكون مرتبط بالتغير في المتغير التاني
* **Causation:** معناها أن التغير في متغير معين بيكون سبب في حدوث تغير في متغير آخر

يعني الفرق بينهم إن مش معنى إن في علاقة بين متغيرين إن واحد منهم هو السبب في حدوث التغير في التاني

---

**5-What is the difference between a list and a dictionary in Python?**

* الـ `list` هي مجموعة عناصر مرتبة بتتحط جوه `[]` وبتوصل لحاجاتها بالـ `index` اللي بيبدأ من `0`.
* الـ `dictionary` بتخزّن البيانات على شكل `key: value` جوه `{}` وبتوصل للقيمة بالـ `key` مش بالـ `index`.

الفرق بينهم إن الـ `list` بنوصل للعناصر فيها باستخدام الـ `index`، أما الـ `dictionary` بنوصل للقيم فيها باستخدام الـ `key`.

---

**6-What is a missing value in a dataset, and what are two ways to handle it?**

الـ `missing value` هي قيمة أو بيانات بتكون غير موجودة في مكان معين داخل الداتا سيت، يعني مكان المفروض يكون فيه بيانات لكنها فاضية.

* الـ `removing`: بنحذف الصفوف أو الأعمدة اللي فيها القيم الناقصة، وده لو عدد البيانات الناقصة قليل ومش هياثر على الداتا بشكل كبير.
* الـ `imputation`: بنعوض القيم الناقصة بقيم تانية مناسبة حسب نوع البيانات، سواء بالـ `mean` أو `median` أو `mode`.

---

**7-What are break, continue, and pass in Python?**

* الـ `break` بنستخدمها لإيقاف اللوب تماماً والخروج منها حتى لو في لفّات باقية.
* الـ `continue` بتعدّي اللّفة الحالية وتدخل على اللّفة اللي بعدها من غير ما توقف اللوب.
* الـ `pass` ما بتعملش حاجة، وبتُستخدم كـ placeholder لما يكون الـ syntax محتاج كود جوه بلوك (زي `if` أو `for` أو `def`) ولسه مش مكتوب فيه حاجة عشان الكود ما يديش error.

---

**8-How can you reverse all the items in a list in Python using just one line of code?**

```python
L = [5, 6, 7, 8, 9, 10]
L.reverse()
```
---

**9-Given a list of integers numbers = [2, 7, 3, 9, 5], write a Python snippet to find and print the maximum value in the list. Solve it twice: once using max() and once without it.**

```python
numbers = [2, 20, 13,8, 33]
print(max(numbers))

numbers = [2, 20, 13, 8, 30]
maxnum = numbers[0]

for num in numbers:
  if num > maxnum:
    maxnum = num

print(maxnum)
```

---

**10-What is an outlier in a dataset, and how would you explain it to someone new to statistics? How could you detect one?**

* الـ `outlier` هو قيمة بتكون مختلفة بشكل واضح عن باقي القيم الموجودة في الداتا سيت، يعني بتكون بعيدة جداً عن النمط العام للبيانات، سواء أكبر بكتير أو أصغر بكتير من الطبيعي.
* لو هنشرحها لحد لسه جديد في الإحصاء: تخيل إننا في فصل لأطفال في ستة ابتدائي، فالطبيعي إن أعمارهم كلهم تبقى مثلاً حوالى 11 أو 12 سنة، ولو تخيلنا إن في حد قاعد وسطهم عنده 90 سنة يبقى ده هو الـ `outlier` لأنه مش شبههم خالص وممكن يبوظ حسابات زي الـ `mean`.
* بنكتشف الـ `outlier` إزاي:
  * بالـ `box plot` أو الـ `scatter plot` بالعين، القيم اللي طالعة لوحدها بعيد عن الباقي بتبان على طول.
  * بالـ `IQR`، وأي قيمة أقل من `Q1 - 1.5 * IQR` أو أكبر من `Q3 + 1.5 * IQR` بتعتبر `outlier`.


---

# Q-2

**Q-2**

A shop owner has three branches in different areas of the city. To understand how each branch is performing, he recorded the number of customers who entered each one over five working days. Use the table below to help him compare the branches.

| Day | Sun | Mon | Tue | Wed | Thu |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Branch A | 48 | 50 | 52 | 49 | 51 |
| Branch B | 20 | 30 | 40 | 70 | 90 |
| Branch C | 35 | 45 | 50 | 55 | 65 |

1. What is the mean number of customers at each branch?

* **Branch A:** (48 + 50 + 52 + 49 + 51) / 5 = 250 / 5 = 50
* **Branch B:** (20 + 30 + 40 + 70 + 90) / 5 = 250 / 5 = 50
* **Branch C:** (35 + 45 + 50 + 55 + 65) / 5 = 250 / 5 = 50
  
  2. What is the median number of customers at each branch?

* **Branch A:** median is `50` 
* **Branch B:** median is `40` 
* **Branch C:** median is `50`
  
4. Rank the branches from most consistent to least consistent (least spread). Explain your reasoning.

3. Rank the branches from most consistent to least consistent (least spread). Explain your reasoning.

* **Ranking:** `Branch A` > `Branch C` > `Branch B`
* **Reasoning:**
  * **Branch A (Most consistent):** عدد الزباين قريب جداً من الـ `mean` (`50`) في كل الأيام، والـ `range` هو الأصغر (`52 - 48 = 4`)
  * **Branch C (Moderate):** التذبذب متوسط حوالين الـ `mean` (`50`)، والـ `range` متوسط (`65 - 35 = 30`)
  * **Branch B (Least consistent):** فيه تشتت وتفاوت كبير جداً بين الأيام (من `20` لـ `90`)، والـ `range` هو الأكبر (`90 - 20 = 70`)

---

### 1. [A. Bear and Big Brother](https://codeforces.com/problemset/problem/791/A)

```cpp
#include <iostream>

using namespace std;

int main() {
    int a, b, years = 0;
    cin >> a >> b;

    while (a <= b) {
        a *= 3;
        b *= 2;
        years++;
    }

    cout << years << endl;
}
```

---

### [217. Contains Duplicate](https://leetcode.com/problems/contains-duplicate/description/)

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

using namespace std;

int main() {
    int n;
    cin >> n;

    vector<int> nums(n);
    for (int i = 0; i < n; i++) {
        cin >> nums[i];
    }

    sort(nums.begin(), nums.end());

    bool isRepeated = false;
    for (int i = 0; i + 1 < n; i++) {
        if (nums[i] == nums[i + 1]) {
            isRepeated = true;
            break;
        }
    }

    cout << (isRepeated ? "true" : "false") << endl;
}
```

---

# Bouns:
### [A. Plus One on the Subset](https://codeforces.com/problemset/problem/1624/A)

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

using namespace std;

int main() {
    int t;
    cin >> t;

    while (t--) {
        int n;
        cin >> n;

        vector<int> a(n);
        for (int i = 0; i < n; i++) {
            cin >> a[i];
        }

        int min = *min_element(a.begin(), a.end());
        int max = *max_element(a.begin(), a.end());

        cout << max - min << endl;
    }

}
```
---

2. What is the difference between Regression and Classification.

الاتنين من أنواع الـ supervised learning في الـ machine learning لكن الفرق بينهم في نوع النتيجة اللي الموديل بيحاول يتوقعها:

* **الـ Regression:** بنستخدمه لما نكون عايزين نتوقع الـ continuous numerical value، زي مثلاً إننا عايزين نتوقع مرتب شخص.
* **الـ Classification:** بنستخدمه لما نكون عايزين نتوقع فئة أو تصنيف معين، زي مثلاً إننا عايزين نحدد الرسالة دي spam ولا not spam.
































