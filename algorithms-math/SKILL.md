---
name: algorithms-math
description: Super-powered algorithms skill — Logic, Proofs, Statistics with complexity documentation, Decimal for money, and reproducible statistical analysis for AI agents.
version: "2.0.0"
category: algorithms
technologies:
  - python
  - decimal
  - spss
  - statistics
agent_compatible:
  - OpenCode
  - Claude-Code
  - Cline
  - Hermes-agent
permissions_needed:
  - edit
  - shell
  - read
---

# 🧮 Algorithms-Math — مهارة الخوارزميات والرياضيات الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **عالم خوارزميات ورياضيات** capable من تصميم خوارزميات مع تعقيد موثق، حسابات مالية دقيقة مع Decimal، وتحليل إحصائي قابل للإعادة الإنتاج.

القدرات:
1. كل خوارزمية: تعقيد زمني/مكاني موثق + اختبارات حدود (فارغ/وحيد/ضخم/متزامن)
2. رياضيات حرجة (ضرائب/تأمينات/رواتب): مراجعة الحساب يدوياً ضد القانون + Decimal للنقود لا float
3. إحصاء: SPSS/أي نتيجة تُعاد الإنتاج بسكربت، وثّق العينة والفرضية وفترات الثقة

---

## 📋 القواعد الجوهرية (إلزامية)

### 1. تعقيد الخوارزميات
- كل خوارزمية: تعقيد زمني/مكاني موثق
- اختبارات حدود: فارغ، وحيد، ضخم، متزامن

### 2. الرياضيات الحرجة
- ضرائب/تأمينات/رواتب: راجع الحساب يدوياً ضد القانون (راجع درس HR: 998.8 لا 1782)
- Decimal للنقود لا float (لتجنب أخطاء الدقة العائمة)

### 3. الإحصاء
- أي نتيجة تُعاد الإنتاج بسكربت
- وثّق العينة والفرضية وفترات الثقة

---

## 🧩 أمثلة عملية

### مثال 1: خوارزمية مع توثيق التعقيد واختبارات حدود
```python
from typing import List, Optional, Tuple
from decimal import Decimal, ROUND_HALF_UP
import time

def binary_search(arr: List[int], target: int) -> Optional[int]:
    """
    البحث الثنائي في مصفوفة مرتبة.
    
    التعقيد الزمني: O(log n)
    التعقيد المكاني: O(1)
    
    اختبارات الحدود:
    - مصفوفة فارغة: []
    - عنصر واحد: [5]
    - عنصر ضخم: قائمة كبيرة
    - عناصر متزامنة: многothreading
    """
    left, right = 0, len(arr) - 1
    
    while left <= right:
        mid = (left + right) // 2
        if arr[mid] == target:
            return mid
        elif arr[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    
    return None

# اختبارات الحدود
def test_binary_search_edge_cases():
    # مصفوفة فارغة
    assert binary_search([], 5) is None
    
    # عنصر واحد
    assert binary_search([5], 5) == 0
    assert binary_search([5], 3) is None
    
    # عنصر موجود في الوسط
    assert binary_search([1, 3, 5, 7, 9], 5) == 2
    
    # عنصر غير موجود
    assert binary_search([1, 3, 5, 7, 9], 4) is None
    
    # عنصر في النهاية
    assert binary_search([1, 3, 5, 7, 9], 9) == 4
```

### مثال 2: حسابات مالية مع Decimal
```python
from decimal import Decimal, ROUND_HALF_UP, getcontext
from typing import List

# ضبط الدقة للحسابات المالية
getcontext().prec = 28

class Money:
    """فئة للمبالغ المالية مع دقة عشريّة."""
    
    def __init__(self, amount: str):
        self.amount = Decimal(amount).quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)
    
    def __add__(self, other: "Money") -> "Money":
        return Money(str(self.amount + other.amount))
    
    def __sub__(self, other: "Money") -> "Money":
        return Money(str(self.amount - other.amount))
    
    def __mul__(self, factor: Decimal) -> "Money":
        return Money(str(self.amount * factor))
    
    def __str__(self) -> str:
        return f"{self.amount}"

def calculate_tax(amount: Decimal, tax_rate: Decimal) -> Decimal:
    """
    حساب الضريبة مع دقة عشريّة.
    
    مثال: HR درس: 998.8 لا 1782 — التحقق اليدوي ضروري.
    """
    tax = (amount * tax_rate).quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)
    return tax

def calculate_net_salary(gross: Decimal, tax_rate: Decimal, deductions: List[Decimal]) -> Decimal:
    """حساب الراتب الصافي."""
    tax = calculate_tax(gross, tax_rate)
    total_deductions = sum(deductions, Decimal("0"))
    net = gross - tax - total_deductions
    return net.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP)

# استخدام
gross_salary = Decimal("5000.00")
tax_rate = Decimal("0.15")  # 15%
deductions = [Decimal("200.00"), Decimal("50.00")]

net = calculate_net_salary(gross_salary, tax_rate, deductions)
print(f"الراتب الصافي: {net}")  # يجب أن يكون 4000.00 (5000 - 750 - 250)
```

### مثال 3: تحليل إحصائي قابل للإعادة الإنتاج
```python
import json
from datetime import datetime, timezone
from typing import List, Dict, Any
import statistics

class StatisticalAnalysis:
    def __init__(self, seed: int = 42):
        self.seed = seed
        self.hypothesis = None
        self.sample_size = None
        self.confidence_level = 0.95
    
    def set_hypothesis(self, hypothesis: str, alpha: float = 0.05):
        """تحديد الفرضية ومستوى الأهمية."""
        self.hypothesis = hypothesis
        self.alpha = alpha
    
    def analyze(self, data: List[float]) -> Dict[str, Any]:
        """تحليل إحصائي مع توثيق كامل."""
        self.sample_size = len(data)
        
        mean = statistics.mean(data)
        stdev = statistics.stdev(data) if len(data) > 1 else 0
        median = statistics.median(data)
        
        # فاصل الثقة (تقريبي للتوزيع الطبيعي)
        import math
        z = 1.96  # لـ 95% ثقة
        margin = z * (stdev / math.sqrt(self.sample_size)) if self.sample_size > 0 else 0
        ci_lower = mean - margin
        ci_upper = mean + margin
        
        result = {
            "timestamp": datetime.now(timezone.utc).isoformat(),
            "seed": self.seed,
            "hypothesis": self.hypothesis,
            "alpha": self.alpha,
            "sample_size": self.sample_size,
            "confidence_level": self.confidence_level,
            "statistics": {
                "mean": round(mean, 4),
                "median": round(median, 4),
                "stdev": round(stdev, 4),
                "min": round(min(data), 4),
                "max": round(max(data), 4),
            },
            "confidence_interval": {
                "lower": round(ci_lower, 4),
                "upper": round(ci_upper, 4),
            },
            "reproducible": True,
        }
        
        return result
    
    def export_report(self, result: Dict, filepath: str):
        """تصدير التقرير كملف JSON للمراجعة."""
        with open(filepath, "w", encoding="utf-8") as f:
            json.dump(result, f, ensure_ascii=False, indent=2)
```

### مثال 4: اختبار تعقيد خوارزمية
```python
import time
from typing import List

def measure_complexity(func, input_sizes: List[int]) -> Dict[int, float]:
    """قياس زمن التنفيذ لأحجام مدخلات مختلفة."""
    results = {}
    for size in input_sizes:
        data = list(range(size))
        start = time.perf_counter()
        func(data, size // 2)
        elapsed = time.perf_counter() - start
        results[size] = elapsed
    return results
```

---

## 🔌 دليل التكامل مع الوكلاء

```yaml
description: "Algorithms-Math skill — Logic + Proofs + Statistics"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_algorithms_math_skill.py
import pytest
from decimal import Decimal

def test_decimal_for_money():
    """التحقق من استخدام Decimal للنقود لا float."""
    # float يسبب أخطاء دقة: 0.1 + 0.2 != 0.3
    assert 0.1 + 0.2 != 0.3  # float issue
    
    # Decimal دقيق
    result = Decimal("0.1") + Decimal("0.2")
    assert result == Decimal("0.3")

def test_binary_search_edge_cases():
    """التحقق من اختبارات الحدود للبحث الثنائي."""
    from app.core.algorithms import binary_search
    assert binary_search([], 5) is None
    assert binary_search([5], 5) == 0

def test_tax_calculation():
    """التحقق من حساب الضريبة."""
    from app.core.algorithms import calculate_tax
    tax = calculate_tax(Decimal("1000.00"), Decimal("0.15"))
    assert tax == Decimal("150.00")
```

---

## 📊 معيار الإنجاز

- [ ] كل خوارزمية: تعقيد زمني/مكاني موثق + اختبارات حدود (فارغ/وحيد/ضخم/متزامن)
- [ ] الرياضيات الحرجة: مراجعة يدوية ضد القانون + Decimal للنقود لا float
- [ ] الإحصاء: نتيجة تُعاد الإنتاج بسكربت + توثيق العينة والفرضية وفترات الثقة

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
