# Inventory Cost Optimization for a Local Bar

An integer programming model that finds the cheapest supplier ordering plan for a real bar, without ever running out of stock.

**Team project** for MATH 5113 Operations Research 1, University of Central Oklahoma (Fall 2026), with AK Kinnamon and Rachel Starkey.

## The problem
A small bar inside an improv theater restocks beer, mixers and liquor from one distributor every two weeks. The bar wanted to know **when to order, what to order and how much to spend** over the next 12 weeks.

## Constraints
- Storage limits for every product
- Products sold only in full cases, some with case minimums
- $200 minimum per order and $1,200 maximum budget per two weeks
- Safety stock: at least 90% of the highest two-week sales ever recorded for each product
- No stockouts

## Approach
- Built a mixed-integer program in **Python** with **Pyomo**, solved with the open-source **GLPK** solver
- Decision variables: lots to buy per product per period, spend per period, and a yes/no order variable so the $200 minimum applies only when an order is placed
- Inventory balance: starting stock + arrivals − sales = ending stock
- Sped up the solver with cutting planes, by removing redundant variables and by adding a constraint implied by the others
- Ran the larger model versions as batch jobs with **Slurm** on UCO's supercomputer

## Results
- **Optimal plan: $970.24** for 16 products over 12 weeks, proven to be the cheapest possible
- **3.4% cheaper** than the bar's last six ordering periods, with **4 orders instead of 6**
- No stockouts, and every product stays within its storage space

### What-if scenarios
| Scenario | Total cost | Orders |
|---|---|---|
| Current plan | $970.24 | 4 |
| Safety stock 80% | $951.14 | 4 |
| Safety stock 100% | $1,000.24 | 4 |
| No order minimum | $970.24 | 7 |
| 50% more storage | $970.24 | 2 |

Safety stock is the only rule that changes cost. More storage would let the bar order just twice for the same cost.

## Files
- `model.ipynb`: Pyomo model
- `report.pdf`: final report

> The bar's sales and pricing data are not included to protect the business's information.
