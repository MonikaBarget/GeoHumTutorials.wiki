# Frequent issues in geocoding and geovisualisation with Python

<details><summary>### Adding Timestamps to Filenames</summary>
Use `datetime.now().strftime('%Y%m%d_%H%M%S')` to create timestamped filenames. This helps differentiate outputs and supports reproducible file handling.
</details>

<details><summary>### Handling Empty Rows</summary>
Empty DataFrame rows cause alignment errors. Check with `pd.isna()` and append `"n/a"` or similar placeholders to maintain consistent list length.
</details>

<details><summary>### Consistent List Management</summary>
To prevent mismatches, update all lists (`lat`, `lng`, `IDs`, etc.) in every loop iteration, including when values are missing or skipped.
</details>

<details><summary>### Geonames API Integration</summary>
Use `geocoder.geonames(address, key=...)` with fallback on feature class `P` or `S`. API failures can return incomplete or null results.
</details>

<details><summary>### Error Handling in Loops</summary>
Catch exceptions like `IndexError` using `try...except`. Append default values instead of stopping the loop to ensure continuity.
</details>

<details><summary>### Appending IDs</summary>
Some rows may lack a valid Geonames ID. Use `row['place_geonames_id'].values[0]` if available; else append `"n/a"` to maintain structure.
</details>

<details><summary>### Placeholder Management</summary>
If geocoding fails, append `"n/a"` to every list involved. This ensures that all list lengths match the DataFrame’s rows.
</details>

<details><summary>### String Splitting for Addresses</summary>
Use `address.split(", ")[0].strip()` to extract the first part of an address string safely, avoiding index or format errors.
</details>

<details><summary>### Assigning Lists to DataFrame</summary>
Always check `len(list) == len(addresses_df)` before assignment. Mismatched lengths will raise errors or result in dropped rows.
</details>

<details><summary>### Debugging Geocoding Logic</summary>
Add `print()` statements or use logging to inspect `address`, `lat`, `lng`, and `ID`. Helps identify silent failures in your geocoding workflow.
</details>

<details><summary>### Geocoding Fallback Options</summary>
Use fallback strategies like switching to `featureClass='S'` if `featureClass='P'` fails. Increases the chance of matching less-standard places.
</details>

