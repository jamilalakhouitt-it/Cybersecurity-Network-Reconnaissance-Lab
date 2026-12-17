# Reconnaissance Methodology

## Purpose

This document describes the planned, repeatable process for reconnaissance in this cybersecurity lab. The goal is to understand the lab target and its exposed services before performing any further assessment.

## Scope and authorization

- Target: a deliberately vulnerable application or virtual machine running inside my own isolated lab.
- Allowed scope: only the exact local IP address or hostname assigned to the lab target.
- Not allowed: public websites, public IP addresses, school or workplace networks, or any system without explicit permission.
- Before each exercise, confirm the target address and verify that it belongs to the lab.

## Process

### 1. Prepare the lab

- Start the lab virtual machines or local containers.
- Confirm that the target application is running.
- Record the lab setup, target name, and date of the exercise.
- Keep the target isolated from unrelated networks.

### 2. Define the target

- Write down the exact authorized target IP address or hostname.
- Confirm the target is reachable from the lab machine.
- Do not scan a wider network range unless it is explicitly part of the isolated lab and has been authorized.

### 3. Perform basic reconnaissance

- Use Nmap only against the confirmed lab target.
- Begin with a limited scan of the specific target.
- Record the command, date, target, and observed output.
- Use service/version detection only when appropriate for the lab exercise.

### 4. Review and document

For each observation, record:

- What was tested.
- Which tool and command were used.
- What the tool reported.
- What the result may mean.
- Any limitations or uncertainty.

Do not label something as a vulnerability based only on an unverified scanner message.

### 5. Recommend defensive improvements

Where relevant, document practical defensive recommendations, such as:

- Disable unnecessary services.
- Restrict access to services that do not need to be public.
- Keep software updated.
- Use strong authentication and least-privilege access.
- Review logs and monitor unexpected network activity.

## Evidence and reporting

Store command output and screenshots in the appropriate project folders. Remove passwords, tokens, personal data, and unrelated identifying information before publishing evidence.

## Current status

This is the planned methodology. Practical tests and findings will be added after they have been performed and verified.

## Ethics

All activities in this repository are for education and defensive learning. Testing is restricted to systems I own or have explicit permission to assess.
