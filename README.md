# Aman Kishore

Head of Product at TruKKer, the Middle East's largest digital freight network. I run product across agentic AI, logistics marketplaces, fintech, and ERP for EMEA and CIS, reporting to the CEO. Before this I spent three years at Yulu scaling micro-mobility operations in India.

I got this job by shipping, not by presenting. That is still how I work.

## What I spend my time on

**Agentic AI in production.** I own the strategy and architecture for our named agents, EVA, Fatima, and Sara, which handle demand capture, supplier sourcing, driver coordination, collections, and customer support. Built with LLM orchestration and AI-assisted development. The numbers I watch: 85% of inbound inquiries automated, 30% faster supplier sourcing, 8,600+ AI-assisted onboardings, 28% fewer operational escalations.

**Marketplaces and platform.** The TruKKer Partner App, a supplier and driver marketplace with digital procurement, bidding, and multi-currency ledgers. Logisty, a 0 to 1 B2C moving platform built with Dubai's RTA. Procure Co, an AI-powered procurement platform conceived and built from zero. And the unified logistics ERP underneath them all.

**The money rails.** Milestone-based carrier settlements, digital wallets, multi-currency payments, and compliant e-invoicing across Saudi Arabia (ZATCA), Turkey (Uyumsoft), and Kazakhstan (1C). Our FinOps program took DSO from 145 days to 95.

## What's in these repos

I build small working tools to pressure-test ideas before they become roadmap items. None of this is company code. All of it reflects how I think.

| Repo | What it shows |
| --- | --- |
| [inquiry-triage-agent](https://github.com/i-am-amankishore/inquiry-triage-agent) | An agentic triage pipeline for inbound freight inquiries: classify, extract, route, draft. Ships with an eval set, because an agent without evals is a demo. |
| [prd-copilot](https://github.com/i-am-amankishore/prd-copilot) | A CLI that turns a messy problem statement into a PRD draft, lints existing PRDs against a quality bar, and scores backlogs with RICE and WSJF. My actual PRD template is in here. |
| [freight-rate-simulator](https://github.com/i-am-amankishore/freight-rate-simulator) | An explainable lane pricing engine. Every quote comes with the math that produced it, because ops teams do not trust black boxes and they are right not to. |
| [settlement-engine](https://github.com/i-am-amankishore/settlement-engine) | The money layer of a freight marketplace in miniature: milestone-based carrier payouts, a double-entry multi-currency ledger, receivables aging, and a DSO report. |
| [discovery-interview-insights](https://github.com/i-am-amankishore/discovery-interview-insights) | Turns a folder of user interviews into ranked themes, each carrying the verbatim quotes that earned it. A theme without a quote is an opinion. |
| [carrier-onboarding-checker](https://github.com/i-am-amankishore/carrier-onboarding-checker) | Completeness, expiry, and consistency checks on onboarding documents. Fails closed, so it never auto-approves anything it cannot fully verify. |

Each repo runs offline with zero API keys and mock data. Add an Anthropic key and the AI parts switch from deterministic rules to a live model. That split is deliberate: a workflow should survive the model being wrong.

## How I work

Ship the boring version first. Put evals on anything an LLM touches before it meets a customer. Money and pricing logic must be explainable to a CFO in one screen. And if a process needs forty slides to explain, the process is the problem.

## Elsewhere

- LinkedIn: [linkedin.com/in/i-am-amankishore](https://www.linkedin.com/in/i-am-amankishore)
- Email: jayaswal.amk@gmail.com
- Based in Bangalore, working across EMEA and CIS
