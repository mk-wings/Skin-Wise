# SkinWise

**Know your skin. Read the label. Buy smarter.**

SkinWise helps people check a skincare product *before* they buy it, and plan a simple morning and evening routine that avoids ingredient clashes.

## What it does

1. **Before You Buy.** You enter a product name or its ingredient list. SkinWise checks the product against your profile and your past reactions and gives a verdict: suitable, use with caution, or not recommended for you.
2. **Routine check.** You list the products you already use, and SkinWise warns about risky combinations, for example a retinoid and an acid in the same evening, and checks that sunscreen is the last step in the morning.
3. **Reminders.** Morning and evening reminders you can add to your phone calendar, or get as browser notifications while the page is open.
4. **Safety first.** Pregnancy, sensitive skin, and warning symptoms are handled with conservative advice and a clear recommendation to see a doctor.

## What it does NOT do

- It does not diagnose skin conditions, including rashes, acne on the back or arms, or moles.
- It does not replace a doctor, dermatologist, or pharmacist.
- It does not recommend medication.
- It does not accept payment from brands or show sponsored products.
- It does not analyse photos of your face.

See [SAFETY.md](SAFETY.md) for the full list of safety rules.

## Project status

Early prototype for a university project. The rules in `data/rules.yaml` are general skincare guidance and have not been clinically validated.

## How it works

- `data/rules.yaml`: ingredient groups and routine rules, each with a plain-language reason.
- `src/routine_rules.py`: loads the rules and checks a routine.
- `src/reminders.py`: creates a calendar file (`.ics`) with morning and evening reminders.
- `src/reminder_page.html`: a simple page that downloads the same reminders and can show browser notifications while open.
- `tests/`: tests for the rules and reminders, including safety cases.

## Routine reminders

Open `src/reminder_page.html` in a browser, choose the times, and download the calendar file. Open it on your phone to add the reminders to your calendar.

**Important:** reminders are a convenience only. They may not always arrive, for example when the phone is off or notifications are blocked. They are not medical advice. If your skin shows warning signs, see a doctor or dermatologist.

## Run locally

```bash
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
pytest
```

## Data and sources

Ingredient groups are based on widely used general skincare guidance. Ingredient safety data for a future version will come from open sources such as the European Commission's CosIng database, with attribution.

## License

MIT. See [LICENSE](LICENSE).
