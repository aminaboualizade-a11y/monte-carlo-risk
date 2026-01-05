# Monte Carlo Portfolio Risk Simulation & Stress Testing

This project builds a Monte Carlo simulation framework to model the distribution of portfolio returns and quantify downside risk using metrics such as:

- Probability of Loss
- Value-at-Risk (VaR)
- Conditional VaR (Expected Shortfall)
- Stress Testing under Shock and Volatility Regime scenarios

The project is implemented in Python using NumPy, Pandas, and Matplotlib and structured in a Jupyter Notebook.

---

## 🎯 Objective

The goal of this project is to move beyond single-point return estimates and instead analyze the full distribution of possible investment outcomes.

Monte Carlo simulation is used to:
- simulate 10,000+ possible future portfolio return paths
- compute annual risk statistics
- evaluate downside risk under stress conditions

This approach reflects real-world risk management practices used in hedge funds and banks.

---

## 📂 Project Structure




---

## 📊 Methodology

### 1️⃣ Estimate parameters from historical returns
- Mean daily return (μ)
- Daily volatility (σ)

### 2️⃣ Run Monte Carlo simulation
- 10,000 simulated price paths
- 252-day investment horizon
- Normally-distributed returns

### 3️⃣ Compute risk metrics
- Probability of annual loss  
- 5% Value at Risk (VaR)  
- 5% Conditional VaR  

### 4️⃣ Stress testing
Two scenarios were analyzed:

✔ **Single –10% Shock Event**  
✔ **Volatility Regime Shift (2× σ)**  

---

## 📈 Key Results

### Baseline Monte Carlo (No Shocks)
- Probability of loss: **0%**
- 5% VaR: **≈ 2.53× initial capital**
- 5% CVaR: **≈ 2.22×**

### Shock Scenario (one –10% day/year)
- Probability of loss: **0%**
- 5% VaR: **≈ 2.59×**
- 5% CVaR: **≈ 2.27×**

### High-Volatility Scenario (σ × 2)
- Probability of loss: **≈ 1.4%**
- 5% VaR: **≈ 1.42×**
- 5% CVaR: **≈ 1.14×**

---

## 🧠 Interpretation

- Under baseline assumptions, the portfolio shows strong positive drift and extremely low loss probability.
- A single shock event had limited impact on VaR, demonstrating a known limitation of VaR in modeling rare tail events.
- When volatility doubled, loss probability and downside tail risk increased meaningfully — showing that volatility regime shifts are a major source of risk.
- Scenario analysis and CVaR provide a clearer picture of tail exposure than VaR alone.

---

## 🛠️ Tech Stack

- Python
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook

---

## 🚀 Next Extensions (Future Work)

- Fat-tail distributions (Student-t)
- GARCH volatility modeling
- Bootstrap Monte Carlo
- Multi-asset portfolios
- Transaction costs

---

## 👤 Author

Amin — aspiring Quant / Risk Analyst  
Toronto, Canada

