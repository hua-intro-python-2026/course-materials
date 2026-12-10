# Εβδομάδα 3 · Ομαδική εργασία (3%), προθεσμία Τετάρτη 16 Δεκεμβρίου, 23:59

**Ιδέα:** το project σας δουλεύει πλέον με **πολλές εγγραφές**: μια λίστα από λεξικά. Κάθε μέλος γράφει **μία** συνάρτηση, με τη σειρά **tests πρώτα, κώδικας μετά**. Τον κώδικα τον γράφετε **εσείς**, όπως στις εβδομάδες 1–2.

## Ποια συνάρτηση γράφει ο καθένας

Ζευγάρια: ένα μέλος το **filter**, ένα το **compute**. Τρίτο μέλος (αν υπάρχει): το **group**.

| Θέμα | `app/filters.py` · επιστρέφει λίστα | `app/stats.py` · επιστρέφει μία τιμή | `app/groups.py` · επιστρέφει λεξικό |
|---|---|---|---|
| Room booking | `bookings_for(bookings, room)` | `is_free(bookings, room, day, start, end)`: True αν καμία κράτηση της αίθουσας εκείνη τη μέρα δεν επικαλύπτεται· 10–12 και 12–14 **δεν** επικαλύπτονται | `hours_per_room(bookings)` |
| Library loans | `loans_of(loans, member)` | `total_late_fees(loans, allowed_days)`: 0.20 € τη μέρα καθυστέρησης, έως 5.00 € ανά δανεισμό, στρογγυλεμένο σε 2 δεκαδικά | `loans_per_member(loans)` |
| Energy use | `readings_for(readings, building)` | `peak_month(readings, building)`: ο μήνας με τις περισσότερες kWh· `None` αν δεν υπάρχουν μετρήσεις | `kwh_per_building(readings)` |
| Cafeteria | `orders_of(orders, item)` | `revenue(orders)`: άθροισμα quantity × price, στρογγυλεμένο σε 2 | `quantity_per_item(orders)` |
| Airline | `flights_to(flights, destination)` | `fullest_flight(flights)`: ο κωδικός της πτήσης με τη μεγαλύτερη αναλογία booked ÷ seats· σε ισοπαλία η πρώτη· `None` αν δεν υπάρχουν πτήσεις | `booked_per_destination(flights)` |
| Child benefit | `applications_with_status(applications, status)` | `monthly_total(applications, per_child)`: per_child × children, μόνο για τις **approved**, στρογγυλεμένο σε 2 | `applications_per_status(applications)` |

Airline και benefits: αν τα πεδία σας είναι διαφορετικά, κρατήστε τα δικά σας, αλλά πάλι ένα filter, ένα compute, ένα group.

## Βήμα 0 · Κλείστε τα ανοιχτά (πρώτα)

Αν έχετε ανοιχτά pull requests από τις εβδομάδες 1–2: review (όπως στο Βήμα 4) και **merge**. Μετά `main` → **Sync**.

## Βήμα 1 · Οι εγγραφές (ένα μέλος, 5′)

Σε νέο branch (π.χ. `add-records`) φτιάξτε το `app/records.py` με μια λίστα `SAMPLE` 3–5 εγγραφών. Αντιγράψτε το block του θέματός σας από το notebook ([week3_lab.ipynb](week3_lab.ipynb), Part C) και αλλάξτε το αν χρειάζεται. Π.χ. για library:

```python
SAMPLE = [
    {"title": "Dune", "member": "maria", "days_kept": 20},
    {"title": "Emma", "member": "nikos", "days_kept": 5},
    {"title": "Ulysses", "member": "maria", "days_kept": 14},
]
```

Pull request → review από το άλλο μέλος → merge → όλοι **Sync**.

## Βήμα 2 · Η συνάρτησή σας: tests πρώτα

1. `main` → Sync → **νέο branch**, π.χ. `add-loans-of`.
2. Στο αρχείο σας (π.χ. `app/filters.py`) γράψτε **μόνο** το όνομα, τις παραμέτρους και το docstring, με σώμα `...`:
   ```python
   def loans_of(loans, member):
       """Return a new list with the loans of member, in the same order. [] if none."""
       ...
   ```
3. Στο `tests/test_filters.py` γράψτε **τουλάχιστον 3 tests**: μια κανονική περίπτωση, ένα όριο, μια «παράξενη» είσοδο (κενή λίστα, τιμή που δεν υπάρχει). Κάθε test με **δικό του όνομα** που ξεκινά με `test_`:
   ```python
   from app.filters import loans_of

   def test_two_loans_of_maria():
       loans = [{"title": "Dune", "member": "maria", "days_kept": 20},
                {"title": "Emma", "member": "nikos", "days_kept": 5},
                {"title": "Ulysses", "member": "maria", "days_kept": 14}]
       assert [l["title"] for l in loans_of(loans, "maria")] == ["Dune", "Ulysses"]

   def test_member_with_no_loans():
       assert loans_of([{"title": "Emma", "member": "nikos", "days_kept": 5}], "zoe") == []

   def test_empty_list():
       assert loans_of([], "maria") == []
   ```
4. `python -m pytest -v` → τα tests σας **αποτυγχάνουν**. Αυτό περιμένουμε: η συνάρτηση δεν έχει γραφτεί ακόμα.
5. **Commit μόνο των tests** (π.χ. `Add tests for loans_of`). Αυτό το commit πρέπει να είναι **πριν** από τον κώδικα· φαίνεται στην καρτέλα **Commits** του pull request και βαθμολογείται.

## Βήμα 3 · Ο κώδικας: από εσάς

6. Γράψτε το σώμα της συνάρτησης. Χρήσιμα μοτίβα από τη διάλεξη:
   - **Φίλτρο:** `result = []` → `for r in records:` → `if ...: result.append(r)` → `return result`
   - **Ομαδοποίηση:** `totals = {}` → `for r in records:` → `totals[key] = totals.get(key, 0) + ποσό` → `return totals`
   - **Μία τιμή:** μια μεταβλητή πριν το loop, ενημέρωση μέσα, `return` **μετά** το loop (όχι μέσα του).
7. `python -m pytest -v` μέχρι να γίνουν όλα πράσινα. Κολλήσατε; Διαβάστε το μήνυμα λάθους από κάτω προς τα πάνω: η τελευταία γραμμή λέει τι πήγε στραβά, και λίγο πιο πάνω φαίνεται σε ποια γραμμή.
8. Commit (π.χ. `Implement loans_of`) → **Publish Branch** → **pull request**. Συμπληρώστε **όλη** την περιγραφή:
   - *What does this change do?* Adds `loans_of(loans, member)` in `app/filters.py`.
   - *How did you check it works?* `python -m pytest -v` → 4 passed. Tests: a member with two loans, a member with none, an empty list.
   - Την ενότητα *AI log* του προτύπου αφήστε την κενή αυτή την εβδομάδα.

## Βήμα 4 · Review του pull request του/της συνεργάτη

Αλλάξτε στο branch του (κάτω αριστερά στο VS Code), τρέξτε `python -m pytest -v` και γράψτε σχόλιο με:
- **(α)** την τελευταία γραμμή του pytest, π.χ. `7 passed`, και
- **(β)** ένα συγκεκριμένο σημείο: μια ερώτηση για μια γραμμή («τι γίνεται αν το `member` δεν υπάρχει;») ή ένα test που λείπει.

Ένα σκέτο «LGTM» δεν μετράει ως review. Μετά **Approve** και **merge**.

## Παραδοτέο, Τετάρτη 16/12, 23:59

- `app/records.py` στο `main`.
- Μία συνάρτηση ανά μέλος, merged, με **3+ tests που έγιναν commit πριν από τον κώδικα**.
- Κάθε pull request με συμπληρωμένη περιγραφή (τι κάνει, πώς το ελέγξατε).
- Κάθε μέλος έκανε ένα review με το αποτέλεσμα του pytest και ένα συγκεκριμένο σημείο.
