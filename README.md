# Zomato Exploratory Data Analysis

Exploratory analysis of 148 Zomato restaurant records using Python, to understand restaurant types, ratings, votes, cost and ordering options.

## Dataset

`zomato_data.csv` has 148 rows and 7 columns.

| Column | Description |
|---|---|
| Restaurant Name | Name of the restaurant |
| Online_Order | Online ordering available (Yes/No) |
| Book_Table | Table booking available (Yes/No) |
| Rate | Rating out of 5 |
| Votes | Number of customer votes |
| Approx_Cost(For Two People) | Approximate cost for two |
| Listed_In(Type) | Buffet, Cafes, Dining or other |

## Tools Used

Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## Data Cleaning

- Converted `Rate` from text (e.g. `4.1/5`) to a number
- Converted column names to lowercase
- Renamed `approx_cost(for two people)` to `approx_cost`
- Checked for missing values and fully duplicated rows (none found)

## Questions and Findings

| Question | Finding |
|---|---|
| Which restaurant type received the most votes? | Dining (20,363 votes) |
| How many restaurants offer table booking? | 8 of 148 records (5.4%) |
| Which restaurants have the most votes? | Empire Restaurant (4,884), followed by Meghana Foods (4,401) |
| Are rating and votes related? | The highest vote counts belong to restaurants rated above 4.0 |
| Which type has the highest average rating? | other (3.91), based on only 8 records |
| Which type is the most common? | Dining (110 of 148 records) |
| What rating is most common? | 3.8 (19 records) |
| Which type has the highest average cost for two? | Buffet (about 671), based on only 7 records |
| Do restaurants with online ordering have better ratings? | Yes, their median rating is higher in this sample |
| Which type has the most records without online ordering? | Dining (77) |

## Conclusion

Dining is the largest category and has the highest total votes, while Buffet has the highest average cost for two. Table booking is uncommon, and online ordering is associated with higher ratings. This is an association, not proof of cause.

## Limitations

- The sample is small (148 records), so the results should not be generalized to all Zomato restaurants.
- Some restaurant names appear more than once (145 unique names). For example, Onesta appears twice in the top 5 by votes.

## How to Run

1. Clone this repository.
2. Install the libraries: `pip install numpy pandas matplotlib seaborn notebook`
3. Keep `zomato_data.csv` in the same folder as the notebook.
4. Open `Zomato_EDA.ipynb` in Jupyter Notebook and run all cells.

## Author

Ashutosh
