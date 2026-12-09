---
name: backend-python
description: Super-powered Python backend skill — FastAPI + SQLAlchemy + Alembic + pytest with production-grade security, testing, and deployment rules for AI agents.
version: "2.0.0"
category: backend
language: python
frameworks:
  - fastapi
  - sqlalchemy
  - alembic
  - pytest
  - pydantic-settings
  - bcrypt
  - python-jose
  - ruff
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

# 🚀 Backend-Python — مهارة الباكند الفائقة (سحريّة وقوية لكل وكيل ذكاء اصطناعي)

## ما يمكن لهذه المهارة أن تفعله في أي وكيل ذكاء اصطناعي

هذه المهارة تحول أي وكيل ذكاء اصطناعي إلى **مطور باكند محترف** capable من بناء أنظمة بايثون إنتاجية من الصفر، مع قواعد صارمة تضمن الأمان، الجودة، والأداء. عند إدراج هذه المهارة في وكيل، يكتسب القدرة على:

1. **بناء APIs سريعة** باستخدام FastAPI مع هيكلية حزم منظمة واستيرادات مطلقة
2. **إدارة قواعد بيانات احترافية** باستخدام SQLAlchemy + Alembic مع ترحيلات آمنة
3. **تأمين التطبيقات** باستخدام bcrypt + JWT + RBAC بأقل مبدأ صلاحية
4. **كتابة اختبارات شاملة** باستخدام pytest مع عزل واختبارات غير متزامنة
5. **ضمان جودة الكود** باستخدام ruff كبوابة إلزامية قبل التسليم
6. **تشغيل في الإنتاج** مع workers، حد معدل، ترقيم، وتجميع اتصالات قاعدة البيانات

---

## 📋 القواعد الجوهرية (إلزامية لكل وكيل)

### 1. هيكلية المشروع والاستيرادات
- الاستيرادات المطلقة من جذر الباكند: `from app...` (ممنوع `backend.app` و `__import__` الديناميكي)
- كل حزمة فيها `__init__.py`
- الإعداد عبر `pydantic-settings` + `model_config` + `@lru_cache get_settings`

### 2. الأمان والمصادقة
- كلمات المرور: `bcrypt` مباشرة (لا `passlib` مع bcrypt 5)
- JWT عبر `python-jose`
- RBAC: أقل صلاحية (راجع دروس نظام الموارد البشرية)
- `manage` يقتضي كل CRUD (CREATE, READ, UPDATE, DELETE)

### 3. قاعدة البيانات والترحيلات
- Alembic: revision فريد لكل ترحيل
- لا FK دائرية (أنشئ الجدول ثم أضف `create_foreign_key`)
- لا index مكرر (عمود `index=True` + صريح بنفس الاسم = DuplicateTable)
- async engine: `pool_size=20`، `pool_pre_ping`

### 4. الاختبار (الذهبي قبل التسليم)
- `pytest` أخضر قبل أي تسليم
- الحسابات في الاختبارات تُراجع يدوياً (الرواتب/الضرائب كانت خاطئة سابقاً)
- async في الاختبارات: أي API غير متزامن يُستدعى بـ `await`/`asyncio.run`
- عزل الاختبارات: الـ singleton المشترك يلوث العد — وثّق baseline وassert الفروق
- أي اختبار جديد معزول (monkeypatch للمجلدات + بدائل httpx الميتة)

### 5. جودة الكود (بوابة إلزامية)
- `ruff check .` + `ruff format .` قبل التسليم
- `ruff` مثبت في `[dev]`
- يكشف `F821` (اسم غير معرّف) الذي ينجو من الاختبارات

### 6. الاستعلامات وSQL
- `S608` (SQL string) يعلو حتى مع bind صحيح
- ابنِ جملة SELECT من أجزاء ثابتة والقيم عبر `?` (لا f-string على القيم)
- وثّق السبب في التعليق

### 7. تشغيل برامج خارجية
- `shlex.split` لكسر الاقتباس (ليس `arguments.split()` الذي يكسر `-c "print(1)"`)
- اقبل صيغة JSON list للتحكم الدقيق
- على ويندوز: `\` داخل اقتباس يُقرأ كتهريب — استعمل `/` أو JSON
- بيئة مفرّغة + `cwd` محصور + قائمة سماح + مهلة

### 8. SQLite مع FastAPI
- `sqlite3` لا يسمح باتصال بين خيوط
- الحل: اتصال لكل خيط عبر `threading.local()` — لا اتصال مشترك ولا `check_same_thread=True`
- عَرِّض `connect()` الذي يُعيد اتصال الخيط الحالي
- افتح اتصالاً جديداً لكل خيط مع `executescript(SCHEMA)`

### 9. السعة والأداء
- workers + حد معدل + ترقيم 50/500 + تجميع DB
- كل شيء per-process ما لم توجد Redis مركزية (وثّق ذلك)
- مخازن الذاكرة = نسخة واحدة فقط
- uvicorn workers=4 في الإنتاج

### 10. بدء التشغيل (بدون أخطاء خفية)
- راجع أن كل راوتر مستورد موجود فعلياً
- لا override لـ `app.openapi` يستدعي نفسه (recursion) — استخدم `get_openapi`

---

## 🧩 أمثلة عملية للاستخدام في الوكيل الذكي

### مثال 1: إنشاء API FastAPI آمنة
```python
from fastapi import FastAPI, Depends, HTTPException
from fastapi.security import HTTPBearer
from pydantic_settings import BaseSettings
from functools import lru_cache
import bcrypt
from jose import JWTError, jwt

class Settings(BaseSettings):
    SECRET_KEY: str = "CHANGE-ME"
    ALGORITHM: str = "HS256"
    ACCESS_TOKEN_EXPIRE_MINUTES: int = 30

    model_config = {"env_file": ".env"}

@lru_cache
def get_settings() -> Settings:
    return Settings()

app = FastAPI(title="Super Backend API", version="2.0.0")

security = HTTPBearer()

def hash_password(password: str) -> str:
    return bcrypt.hashpw(password.encode(), bcrypt.gensalt()).decode()

def verify_password(plain: str, hashed: str) -> bool:
    return bcrypt.checkpw(plain.encode(), hashed.encode())

#rue: مثال على نقطة نهاية آمنة مع RBAC
@app.post("/users/{user_id}/manage")
async def manage_user(user_id: int, current_user: dict = Depends(security)):
    # RBAC: manage يقتضي كل CRUD
    if current_user.get("role") != "admin":
        raise HTTPException(status_code=403, detail="Insufficient permissions")
    return {"status": "ok", "user_id": user_id}
```

### مثال 2: نموذج SQLAlchemy مع ترحيل Alembic
```python
from sqlalchemy import Column, Integer, String, DateTime, ForeignKey
from sqlalchemy.orm import declarative_base, relationship
from sqlalchemy.sql import func
import datetime

Base = declarative_base()

class User(Base):
    __tablename__ = "users"
    id = Column(Integer, primary_key=True, index=True)
    email = Column(String(255), unique=True, index=True, nullable=False)
    hashed_password = Column(String(255), nullable=False)
    role = Column(String(50), default="user")
    created_at = Column(DateTime(timezone=True), server_default=func.now())

# أمر إنشاء الترحيل:
# alembic revision --autogenerate -m "create_users_table"
# alembic upgrade head
```

### مثال 3: اختبار pytest مع async
```python
import pytest
from httpx import AsyncClient
from app.main import app

@pytest.mark.asyncio
async def test_secure_endpoint():
    async with AsyncClient(app=app, base_url="http://test") as ac:
        response = await ac.post("/users/1/manage", headers={"Authorization": "Bearer admin-token"})
        assert response.status_code == 200
```

---

## 🔌 دليل التكامل مع الوكلاء (Agent Integration)

### OpenCode
أضف هذا إلى `C:\Users\ce\.config\opencode\agents\backend-python.md`:
```yaml
description: "Backend Python skill — FastAPI + SQLAlchemy + Alembic + pytest"
mode: edit
permissions: [edit, shell, read]
```
المتن =system prompt من ملف SKILL.md أعلاه.

### Claude Code
أضف إلى `.claude/skills/backend-python.md` مع مرجع لملف SKILL.md.

### Cline
أضف إلى `.clinerules` في جذر المشروع مع تعليمات Custom Instructions في الواجهة.

### Hermes-agent
المهارة = مجلد `skills/backend-python/SKILL.md` مع العنوان + متى تُستخدم + خطوات.

---

## 🧪 testes (اختبارات للتحقق)

```python
# tests/test_backend_skill.py
def test_ruff_gate():
    """التحقق من أن ruff مفعّل كبوابة."""
    import subprocess
    result = subprocess.run(["ruff", "check", "."], capture_output=True, text=True)
    assert result.returncode == 0, f"ruff check failed: {result.stderr}"

def test_password_hashing():
    """التحقق من تشفير كلمات المرور."""
    import bcrypt
    hashed = bcrypt.hashpw(b"test123", bcrypt.gensalt())
    assert bcrypt.checkpw(b"test123", hashed)

def test_jwt_settings():
    """التحقق من إعدادات JWT."""
    from app.core.settings import get_settings
    settings = get_settings()
    assert settings.SECRET_KEY != "CHANGE-ME" or settings.ENV == "development"
```

---

## 📊 معيار الإنجاز (Definition of Done)

- [ ] `pytest` أخضر (جميع الاختبارات تمر)
- [ ] `ruff check .` نظيف بدون أخطاء
- [ ] `ruff format .` مطبّق
- [ ] كلمات المرور مشفرة بـ bcrypt (لا passlib مع bcrypt 5)
- [ ] JWT مفعل مع secret من `.env` فقط
- [ ] Alembic ترحيلات حديثة (لاFK دائرية)
- [ ] RBAC مطبق بمبدأ أقل صلاحية
- [ ] جميع الاستيرادات مطلقة من جذر الباكند
- [ ] لا أسرار في الكود أو README أو `.env.example`

---

## 🔒 حقوق الاستخدام

مفتوحة المصدر تحت رخصة **MIT** — متاحة لجميع المطورين ووكلاء الذكاء الاصطناعي للاستخدام والتعديل والنشر.
