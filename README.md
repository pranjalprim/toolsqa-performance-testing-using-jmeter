# ToolsQA Performance Testing Using BlazeMeter & Apache JMeter

A performance and load testing project targeting **ToolsQA** (`https://www.toolsqa.com`), recorded and converted via **BlazeMeter** and executed using **Apache JMeter (5.6.3)** to evaluate HTTP response behavior, elapsed/latency timings, connection overhead, and transaction reliability under simulated concurrent load.

---

## Table of Contents
- [Project Overview](#project-overview)
- [Test Plan Architecture (`toolsqa.jmx`)](#test-plan-architecture-toolsqajmx)
- [Execution & Reporting Details (`toolsqa.jtl` & HTML Dashboard)](#execution--reporting-details-toolsqajtl--html-dashboard)
- [End-to-End Testing Workflow](#end-to-end-testing-workflow)
- [Repository Structure](#repository-structure)
- [How to Execute & Inspect Reports](#how-to-execute--inspect-reports)
- [Best Practices & Notes](#best-practices--notes)

---

## Project Overview

This test suite simulates multiple concurrent virtual users browsing key pages of **ToolsQA** (`www.toolsqa.com`) within a grouped transaction (`Test`). Requests are validated using response assertions (`200` and `OK`), while raw execution metrics are captured in `.jtl` format and rendered into an interactive **Apache JMeter HTML Dashboard** (including **APDEX**, **Requests Summary**, **Statistics**, **Errors**, **Top 5 Errors by sampler**, and **Charts** such as *Over Time*, *Throughput*, *Response Times*, and *Customs Graphs*).

---

## Test Plan Architecture (`toolsqa.jmx`)

- **JMeter & Plan Metadata:**
  - JMeter Version: `5.6.3` (Test plan version `1.2`, properties `5.0`)
  - Test Plan Name: `RECORD 11-27-26 7.09.35 PM` (created via BlazeMeter converter)
  - Base Variable: `BASE_URL_1` set to `www.toolsqa.com`
- **Configuration & Manager Elements:**
  - `HTTP Header manager`: Sends browser-like headers (`User-Agent` for Windows/Chrome `158.0.0.0`, `Accept`, `Upgrade-Insecure-Requests`, `sec-ch-ua`, `sec-ch-ua-mobile`, `sec-ch-ua-platform`, and `Sec-Fetch-*` headers)
  - `User Defined Variables` & `HTTP Request Defaults`
  - `DNS Cache Manager` (`clearEachIteration: true`, custom resolver disabled)
  - `HTTP Authorization Manager`
  - `HTTP Cookie Manager` (`clearEachIteration: true`)
  - `HTTP Cache Manager` (`clearEachIteration: true`, `useExpires: false`)
- **Thread Group & Transaction Controller:**
  - `Thread Group`: Configured with `200` threads (`num_threads`), `10`-second `ramp_time`, `1` loop iteration, duration `0`, delay `0`, `same_user_on_next_iteration: true`, and `on_sample_error: continue`
  - `TransactionController` (`Test`): Aggregates `4` HTTP GET requests (`includeTimers: false`)
- **HTTP Samplers (GET over HTTPS, Port `0`):**
  - `selenium-training`: `https://${BASE_URL_1}/selenium-training?q=headers` (`Constant Timer` delay: `0` ms)
  - `about`: `https://${BASE_URL_1}/about` (`Constant Timer` delay: `17496` ms)
  - `categories`: `https://${BASE_URL_1}/categories` (`Constant Timer` delay: `15674` ms)
  - `rest-assured`: `https://${BASE_URL_1}/categories/rest-assured` (`Constant Timer` delay: `4783` ms)
- **Assertions & Listeners:**
  - `Response Assertion` (`Response Code` = `200`, test type `8`) and `Response Assertion` (`Response Message` = `OK`, test type `8`) on each sampler
  - `ResultCollector` (`View Results Tree`) configured at sampler and thread group levels

---

## Execution & Reporting Details (`toolsqa.jtl` & HTML Dashboard)

- **Source Log File:** `toolsqa.jtl` (`timeStamp,elapsed,label,responseCode,responseMessage,threadName,dataType,success,failureMessage,bytes,sentBytes,grpThreads,allThreads,URL,Latency,IdleTime,Connect`)
- **Reported Dashboard Window:** `11/27/26 7:57 PM` to `11/27/26 7:58 PM` (with JMeter GUI sample activity also observed around `2026-11-27 19:48:18 BDT`)
- **Transaction Summary (`Test`):** Logged entries report `4` samples per transaction with `0` failing samples (`success: true`, `responseCode: 200`, `responseMessage: OK`)
- **Dashboard Sections & Views:**
  - **General Info:** Source file (`toolsqa.jtl`), Start Time, End Time, Filter for display
  - **APDEX & Requests Summary:** Application Performance Index table and Flot summary chart
  - **Statistics, Errors & Top 5 Errors by Sampler:** Aggregated performance and error tables
  - **Charts & Custom Graphs:** *Over Time*, *Throughput*, *Response Times*, and *Customs Graphs (Over Time)*

---

## End-to-End Testing Workflow

1. **Record Scenario in BlazeMeter:** Capture real user navigation across `www.toolsqa.com` pages and export/convert the test script into JMeter `.jmx` format.
2. **Refine & Configure in Apache JMeter (`5.6.3`):** Review samplers, timers, assertions, and thread settings (`200` threads, `10`s ramp-up) in `toolsqa.jmx`.
3. **Run Load Test & Capture `.jtl`:** Execute the test plan and record sample metrics into `toolsqa.jtl`.
4. **Generate & Analyze HTML Dashboard:** Build the HTML dashboard report and inspect response times, throughput, APDEX, and error tables.

---

## Repository Structure

```text
toolsqa-performance-testing-using-jmeter/
├── README.md                          # Detailed documentation and test setup
├── toolsqa.jmx                        # BlazeMeter-converted JMeter test plan
└── results/
    ├── toolsqa.jtl                    # Raw JMeter sample execution results
    └── report/
        ├── index.html                 # Main JMeter HTML Dashboard entry point
        ├── content/                   # Dashboard CSS, JS, images, and chart pages
        └── sbadmin2-1.0.7/            # Dashboard UI template assets
