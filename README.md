# ⚡ Predictive Hourly Netting EV Charger via Shelly Hardware

A advanced Home Assistant automation framework designed to achieve zero-carbon footprint EV charging on a micro-solar setup (2.5kW peak, no battery storage) by leveraging hourly grid netting balance telemetry from a **Shelly Pro 3EM**.

## 📖 Operational Context
Many grid operators (such as Tauron in Europe) utilize an **hourly energy netting model**. Energy "borrowed" from the infrastructure during a discrete 60-minute window carries zero utility cost, provided the exact same amount of localized solar generation is returned to the grid before the active hour ends. 

This project optimizes this specific market mechanism to charge an Electric Vehicle drawing **3 kW** from a minor **2.5 kW** solar array without incurring grid costs or requiring physical battery storage investments.

## 🛠️ System Hardware Stack
* **Shelly Pro 3EM:** Main distribution panel auditor tracking 3-phase real-time power, active energy import, and energy export.
* **Shelly Smart Relay with Power Metering (Gen4/Pro):** Mounted inline at the dedicated vehicle charging terminal socket for calculated load switching.

## 📈 System Core Architecture

[ Solar Array 2.5kW ]      [ Main Grid Infeed ]
│                          │
▼                          ▼
[ Inverter Data ] ──► [ Home Assistant Core ] ◄── [ Shelly Pro 3EM ]
│
▼ (Predictive Algorithmic Output)
[ Shelly Smart Relay ]
│
▼
[ PHEV / EV Charging ]


### The Predictive Budgeting Algorithm
Rather than making basic reactive decisions based on real-time spikes, this automation executes an **hourly dynamic budgeting script** every 60 seconds:
1.  **Telemetry Audit:** Pulls cumulative hour-to-date imported and exported energy data directly from the **Shelly Pro 3EM**.
2.  **Solar Forecasting Integration:** Merges instantaneous generation figures with short-term predictive modeling to forecast remaining generation windows.
3.  **Allocated Runtimes:** Derives the precise window length (in minutes) during which the car can charge at full 3 kW capacity without pushing the final hourly balance past zero.
4.  **Pulse Execution:** Commands the **Shelly Smart Relay** to switch the socket for the calculated safe time window.

## 📁 Repository File Layout
* `configuration.yaml`: System configurations defining custom mathematical template sensors, tracking integrations, and statistical aggregation structures.
* `automations.yaml`: Dynamic automation algorithms dividing calculation tasks across workdays and holidays under specific price rules.
* `dashboards.yaml`: Complete custom Lovelace frontend cards utilizing `apexcharts-card` for multi-axis rendering and zero-balance analytical views.

## 📊 Performance & Economic Analysis
By tracking and modeling netting boundaries, this automation converts the utility infrastructure into a free virtual battery bank during seasonal operations (March to October).

### Return on Investment (ROI) Metrics:
* **Baseline Commute:** 50 km daily target (~1,500 km monthly).
* **Alternative Fuel Costs (ICE):** ~€163 per month.
* **Standard Unmanaged Grid Charging:** ~€56 per month.
* **Shelly Smart Netting Cost:** ~€11 per month (accounting for occasional adverse rain conditions).
* **Hardware Payback Window:** The system achieved a total capital amortization ROI within **6 weeks** of initial field deployment.

## 📜 License
This project is open-source and licensed under the MIT License.
