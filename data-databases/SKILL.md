---
name: data-databases
description: Super-powered database skill — PostgreSQL + TimescaleDB + Redis with production-grade migrations, security, and data integrity rules for AI agents.
version: "2.0.0"
category: database
technologies:
  - postgresql
  - timescaledb
  - redis
  - alembic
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

# 🗄️ Data-Databases — مهارة قواعد البيانات الفائقة

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل إلى **مهندس قواعد بيانات محترف** capable من تصميم وإدارة قواعد بيانات إنتاجية مع PostgreSQL، TimescaleDB، وRedis مع ضمان الأمان، التكامل، والأداء.

القدرات:
1. تصميم جداول وقواعد بيانات مع PostgreSQL + ترحيلات Alembic
2. إدارة بيانات السلاسل الزمنية مع TimescaleDB (hypertable + time_bucket)
3. التخزين المؤقت السريع مع Redis
4. ضمان سلامة البيانات مع ترميز UTF-8 صريح ومعالجة أخطاء Unicode
5. منح الصلاحيات بأقل مبدأ للأمان
6. تواريخ UTC موحدة عبر النظام

---

## 📋 القواعد الجوهرية (إلزامية)

### 1. السيرفر والاتصال
- السيرفر: `C:\pgsql` على المنفذ 5432
- psql لا يقرأ المسارات العربية → انسخ ملفات SQL إلى `C:\pgload` أولاً
- جميع عمليات `write_text`/`read_text` بترميز UTF-8 صريح + التقاط `UnicodeError`

### 2. الترحيلات والمخطط (Schema)
- Alembic هو المرجع عند التعارض مع `schema.sql` (راجع درس Mawasilati)
- الترتيب: `create_all` التطبيق → ترحيلات 0002
- ممنوع PARTITION بدون تضمين مفتاح التقسيم في كل UNIQUE/PK (راجع درس Al-La-eeb)
- للبيئة التطويرية: جداول عادية + ملاحظة

### 3. TimescaleDB
- امتدادات Timescale (hypertable / time_bucket) تعمل فقط على TimescaleDB
- وثّق الفجوة إذا كانت قاعدة البيانات PostgreSQL عادية

### 4. الأمان والمستخدمين
- GRANT لكل مستخدم مشروع على قاعدته بعد الحقن
- كلمات المرور في `.env` فقط — nunca في الكود

### 5. التواريخ
- كل naive يُفترض UTC عند المقارنة (راجع درس Allamni identity)

---

## 🧩 أمثلة عملية

### مثال 1: نموذج SQLAlchemy مع PostgreSQL
```python
from sqlalchemy import Column, Integer, String, DateTime, ForeignKey, Index
from sqlalchemy.orm import declarative_base, relationship
from sqlalchemy.sql import func

Base = declarative_base()

class SensorReading(Base):
    __tablename__ = "sensor_readings"
    id = Column(Integer, primary_key=True, index=True)
    sensor_id = Column(String(100), nullable=False, index=True)
    value = Column(Integer, nullable=False)  # استخدام Integer للنقود/القيم الحرجة
    recorded_at = Column(DateTime(timezone=True), server_default=func.now())
    
    __table_args__ = (
        Index("ix_sensor_readings_sensor_time", "sensor_id", "recorded_at"),
    )
```

### مثال 2: ترحيل Alembic
```python
# alembic/versions/0002_create_sensor_readings.py
from alembic import op
import sqlalchemy as sa

def upgrade():
    op.create_table(
        "sensor_readings",
        sa.Column("id", sa.Integer(), primary_key=True, index=True),
        sa.Column("sensor_id", sa.String(100), nullable=False, index=True),
        sa.Column("value", sa.Integer(), nullable=False),
        sa.Column("recorded_at", sa.DateTime(timezone=True), server_default=sa.func.now()),
    )
    op.create_index("ix_sensor_readings_sensor_time", "sensor_readings", ["sensor_id", "recorded_at"])

def downgrade():
    op.drop_table("sensor_readings")
```

### مثال 3: TimescaleDB Hypertable
```sql
-- تفعيل امتداد TimescaleDB
CREATE EXTENSION IF NOT EXISTS timescaledb;

-- تحويل الجدول إلى hypertable
SELECT create_hypertable('sensor_readings', 'recorded_at', if_not_exists => TRUE);

-- استعلام تجميعي للسلاسل الزمنية
SELECT sensor_id, time_bucket('1 hour', recorded_at) AS hour, AVG(value)
FROM sensor_readings
GROUP BY sensor_id, hour
ORDER BY hour DESC;
```

### مثال 4: Redis 캐ش مع TTL
```python
import redis
import json

r = redis.Redis(host="localhost", port=6379, decode_responses=True)

def get_cached(key: str, ttl: int = 300):
    value = r.get(key)
    if value:
        return json.loads(value)
    return None

def set_cached(key: str, data: dict, ttl: int = 300):
    r.setex(key, ttl, json.dumps(data, ensure_ascii=False))
```

---

## 🔌 دليل التكامل مع الوكلاء

أضف إلى ملف الوكيل:
```yaml
description: "Data-Databases skill — PostgreSQL + TimescaleDB + Redis"
mode: edit
permissions: [edit, shell, read]
```

---

## 🧪 testes

```python
# tests/test_database_skill.py
import pytest

def test_utf8_encoding():
    """التحقق من ترميز UTF-8 صريح."""
    content = "مرحبا بالعربية 🚀"
    encoded = content.encode("utf-8")
    decoded = encoded.decode("utf-8")
    assert decoded == content

def test_utc_assumption():
    """التحقق من أن التواريخ naive تُعامل كـ UTC."""
    from datetime import datetime, timezone
    naive = datetime(2026, 1, 1, 12, 0, 0)
    aware = naive.replace(tzinfo=timezone.utc)
    assert aware.tzinfo == timezone.utc
```

---

## 📊 معيار الإنجاز

- [ ] جميع ملفات SQL تبدأ بتعليمات SQL صالحة (لا نص بايثون في البداية)
- [ ] ترميز UTF-8 صريح في جميع عمليات القراءة/الكتابة
- [ ] ترحيلات Alembic محدثة (لا FK دائرية)
- [ ] TimescaleDB الموثق فقط عند توفر الامتداد
- [ ] GRANT مطبقة لكل مستخدم مشروع
- [ ] كلمات المرور في `.env` فقط
- [ ] التواريخ naive تُفترض UTC

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT**.
