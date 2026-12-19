PiranaBot — System Architecture, Telemetry & QA Documentation



Intellectual Property Notice: Core execution algorithms, proprietary risk-scoring models, and production source code are maintained in private repositories to protect intellectual property. This public repository documents the high-level system architecture, API integration workflows, quality assurance (QA) methodologies, and live telemetry optimization processes.

1. Project Overview

PiranaBot is a 24/7, rule-based algorithmic execution and risk management engine built for digital asset futures. Designed to eliminate emotional execution bias and psychological fatigue, the system operates on a non-custodial architecture, connecting directly to exchange infrastructure via restricted, trade-only API keys.
• Current Stage: Functional Local MVP (Windows PowerShell / CLI Execution)
• Core Focus: Automated Risk Management, Real-Time Telemetry, and Closed-Loop Execution

2. High-Level System Architecture

The system operates as an event-driven pipeline separating market data ingestion, deterministic risk evaluation, order execution, and remote human-in-the-loop monitoring.

+-----------------------+       +-------------------------+       +-----------------------+

|  Binance Futures API  | ----> |   Core Decision & Risk  | ----> |  Order Execution &    |
| (Market Data / Stream)|       |   Engine (Private)      |       |  Position Management  |
+-----------------------+       +-------------------------+       +-----------------------+

                                             |                                |
                                             v                                v
                                +-------------------------+       +-----------------------+

                                |  Local CLI / PowerShell | <---> |   Two-Way Telegram    |
                                |  Logging & Diagnostics  |       |   Control & Telemetry |
                                +-------------------------+       +-----------------------+


Core Infrastructure Components

• Exchange Connectivity (REST / WebSocket APIs): Real-time price feed monitoring, order book verification, and automated order routing via Binance Futures API.
• Programmatic Risk Controls: Automated dynamic Trailing Stop mechanisms and instant Break-Even triggers designed to protect capital during high-volatility events.
• Two-Way Remote Telemetry (Telegram Bot API): Instant push notifications for every order execution, stop-loss trigger, and system health alert, paired with remote command execution (pause, resume, status check, emergency close).
• Web & Edge Deployment: Public landing page (piranabot.com) deployed with DNS routing, SSL security, and edge caching via Cloudflare.

3. Quality Assurance (QA) & Testing Methodology

Because the engine operates in live financial environments, continuous testing and validation are core pillars of the development lifecycle. Every logic update undergoes structured testing before live deployment:
• Functional Testing: Verifying that API payloads, authentication headers, and order parameters execute accurately under normal market conditions.
• Regression Testing: Ensuring that newly added risk modules or sentiment hooks do not break existing position-tracking or Telegram reporting functions.
• Live Environment & CLI Monitoring: Tracking real-time execution logs via Windows PowerShell terminal to measure latency, API rate-limit compliance, and exception handling.
• Edge-Case & Volatility Simulation: Testing system behavior during sudden liquidity spikes, temporary network drops, and consecutive stop-loss sequences.

4. Sample QA Case Study: Consecutive Stop-Loss Optimization

This anonymized case study demonstrates the root-cause analysis and iterative optimization workflow applied during MVP testing.

QA Phase	Details & Actions Taken
Issue Identified
	During high-volatility sideways markets, rapid consecutive stop-loss triggers caused gradual equity drawdown despite accurate initial trend detection.
Root Cause Analysis
	Telemetry logs and execution charts revealed that re-entry cooldown timers were too short, allowing the engine to re-enter unstable price ranges immediately after a stop-out.
Corrective Action
	Implemented dynamic cooldown thresholds and adjusted Break-Even trigger sensitivity; deprecated underperforming re-entry rules.
Verification (Regression)
	Monitored updated build across live terminal sessions and Telegram logs; verified reduced drawdown frequency without disrupting primary trend-capture logic.


5. Technical Stack & Tools

• Execution & Scripting: Python, Windows PowerShell / CLI
• APIs & Integrations: Binance Futures REST/WebSocket API, Telegram Bot API, X (Twitter) API
• Web & Infrastructure: HTML5, Framer, Cloudflare (DNS & Edge Routing), Browser DevTools (Network/Elements Inspection)
• Workflow: AI-Assisted Rapid Prototyping, Telemetry-Driven Optimization, Structured Bug & Logic Reporting

Contact & Links

• Live Project: piranabot.com
• LinkedIn: linkedin.com/in/demirkadir
