# Marketing skills για Claude Code

12 skills στα ελληνικά που δουλεύουν το marketing μιας μικρής επιχείρησης βήμα-βήμα, με κοινή μνήμη μεταξύ τους.

*Greek-language Claude Code skills that take a small business through its marketing step by step, sharing one set of business files.*

## Τα skills

| Εντολή | Τι παραδίδει |
|---|---|
| `/themelia` | Προφίλ επιχείρησης και 4 βασικές αποφάσεις. **Ξεκίνα από εδώ.** |
| `/ariadni` | Διάγνωση, μία προτεραιότητα, πλάνο 90 ημερών |
| `/sokratis` | Ιδανικός πελάτης, με πραγματικές φράσεις πελατών |
| `/aristotelis` | Μοναδικός μηχανισμός |
| `/archimidis` | Προσφορά και τιμή |
| `/ifaistos` | Premium πρόγραμμα 8 εβδομάδων |
| `/ermis` | Μήνυμα, pitch, hero |
| `/daidalos` | Landing page με HTML |
| `/athina` | Ακολουθίες email |
| `/dimosthenis` | Webinar |
| `/peitho` | Διαφημίσεις Meta |
| `/epiktitos` | Προσωπικά εμπόδια. Δεν είναι θεραπεία. |

## Εγκατάσταση

Αντίγραψε **και τους 12 φακέλους μαζί**, γιατί μοιράζονται τα αρχεία του `themelia`:

```bash
git clone https://github.com/georgehadji/marketing-skills
cp -r marketing-skills/.claude/skills/* ~/.claude/skills/
```

Μετά άνοιξε νέο session στον φάκελο της επιχείρησής σου και γράψε `/themelia`.

## Πώς δουλεύει

- Κάθε skill ρωτά ένα πράγμα τη φορά, ή δίνει γρήγορη έκδοση με σημειωμένες υποθέσεις αν τη ζητήσεις.
- Ό,τι αποφασίζεται γράφεται στον φάκελο `marketing/` του project και το διαβάζουν τα υπόλοιπα skills.
- Ισχυρισμοί χωρίς απόδειξη σημειώνονται αντί να επινοούνται.
- Μετά τη δημοσίευση καταγράφονται αποτελέσματα, ώστε η επόμενη έκδοση να βασίζεται σε αυτά.

Ο φάκελος `marketing/` περιέχει στοιχεία της επιχείρησής σου. Μην τον ανεβάζεις σε δημόσιο repo. Το `.gitignore` εδώ τον εξαιρεί ήδη.

## Προέλευση

Τα ονόματα των agents και η σειρά των σταδίων ακολουθούν το MSC AI Lab του Marketing School (Βασίλης Παππάς). Οι οδηγίες γράφτηκαν ανεξάρτητα και δεν είναι τα prompts εκείνης της εφαρμογής. Το project δεν συνδέεται με το Marketing School ούτε έχει την έγκρισή του.
