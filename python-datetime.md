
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