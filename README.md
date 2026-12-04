# Smart-student-forms-system

# יצירת סביבה וירטואלית
python -m venv .venv

# הפעלת הסביבה (Windows)
.venv\Scripts\activate
# הפעלת הסביבה (Mac/Linux)
source .venv/bin/activate

# התקנת הספריות הנדרשות
pip install -r requirements.txt

את ההגדרות הבאות יש לשמור מקומית בקובץ `.env` ולא להעלות אותו ל-Git.
יש להחליף את ערכי הדוגמה בפרטי החיבור של הפרויקט שלך.

```dotenv
# הגדרות חיבור ל-Supabase PostgreSQL
DATABASE_URL=postgresql+psycopg2://YOUR_DB_USER:YOUR_DB_PASSWORD@YOUR_DB_HOST:5432/YOUR_DB_NAME?sslmode=require

# הגדרות Supabase לצד השרת בלבד
SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
SUPABASE_KEY=YOUR_SERVER_SIDE_KEY
```

הרצת השרת:
cd backend
python -m uvicorn app:app --reload
