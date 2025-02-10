
- https://github.com/Mahdisadjadi/arxivscraper
- dictionary of dictionary
- https://www.w3schools.com/python/python_dictionaries_nested.asp
- print(myfamily["child2"]["name"]) 
- 


## Here's how to process a dictionary of dictionaries in parallel in Python, using the multiprocessing module.

```
import multiprocessing

def process_item(key, inner_dict):
    # Process each inner dictionary
    results = {}
    for inner_key, value in inner_dict.items():
        # Perform operations on inner_key and value
        results[inner_key] = value * 2  # Example operation
    return key, results

def process_dictionary(data):
    with multiprocessing.Pool() as pool:
        results = pool.starmap(process_item, data.items())
    return dict(results)

if __name__ == '__main__':
    data = {
        'A': {'a': 1, 'b': 2, 'c': 3},
        'B': {'d': 4, 'e': 5, 'f': 6},
        'C': {'g': 7, 'h': 8, 'i': 9}
    }

    processed_data = process_dictionary(data)
    print(processed_data)
    # Expected Output:
    # {'A': {'a': 2, 'b': 4, 'c': 6}, 'B': {'d': 8, 'e': 10, 'f': 12}, 'C': {'g': 14, 'h': 16, 'i': 18}}
```