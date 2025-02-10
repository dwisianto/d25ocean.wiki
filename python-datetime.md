

### Python Iterate Weekday not weekend

- https://stackoverflow.com/questions/10984741/loop-through-dates-except-for-weekends
```
start = datetime(2012, 1, 1)
end = datetime(2012, 10, 6)
delta = timedelta(days=1)
d = start
diff = 0
weekend = set([5, 6])
while d <= end:
    if d.weekday() not in weekend:
        diff += 1
    d += delta
```

### Python Iterate Monday

```
import datetime

def iterate_mondays(start_date, end_date):
    """
    Iterates through every Monday between a start and end date.

    Args:
        start_date (datetime.date): The starting date.
        end_date (datetime.date): The ending date.
    """
    current_date = start_date
    while current_date <= end_date:
        if current_date.weekday() == 0:  # Monday is 0
            yield current_date
        current_date += datetime.timedelta(days=1)

# Example usage:
start_date = datetime.date(2025, 2, 3)
end_date = datetime.date(2025, 3, 3)

for monday in iterate_mondays(start_date, end_date):
    print(monday)
```