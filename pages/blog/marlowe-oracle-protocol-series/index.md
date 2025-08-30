---
title: "Marlowe Oracle Protocol Series. Part 1: Introduction"
date: 2025/08/30
description: "A series of articles exploring the Marlowe Oracle Protocol, its architecture, and its applications."
author: "Tomasz Rybarczyk (aka @paluh)"
---
Welcome to the Marlowe Oracle Protocol series! This collection of articles delves into the intricacies of the Marlowe Oracle Protocol, exploring its architecture, functionality, and potential applications within the Cardano ecosystem.

As we are working on a more formal specification of the protocol (which can be found [here](https://github.com/marlowe-lang/marlowe-oracle-protocol)), this series aims to provide a more approachable introduction to the concepts and ideas behind the protocol. Additionally it will cover in more details some aspects of the architecture.

## Why Marlowe Oracle Protocol?

Marlowe has really interesting properties which make it a great fit for building oracle solutions directly on-chain:

* Marlowe contract is possibly visible on the chain. Some details can be hidden (merkleized), but some can be visible.

* Marlowe has a really simple to analyze structure and well defined semantics.

* Marlowe contract is able to accept inputs in a safe way and execute payments.

* Marlowe provides a ready to use backend with custom indexers and tooling as well as TypesScript SDK.

Given these properties, we can build a protocol which allows to formulate a request to the oracle and perform a payment for it in a way that is safe and easy to discover on the chain.

## Series structure

This series will follow the structure of the protocol specification. We will extend the protocol description with examples, diagrams and hopefully useful code snippets in Typescript so that it is easier to understand how to use the protocol in practice.

> Probably we want to structure the series following the CIP structure. Let's focus first on the core protocol part. Here we have the corresponding ToC of the spec:
>
>  - [Core protocol](#core-protocol)
>    - [Assumptions](#assumptions)
>    - [Oracle query](#oracle-query)
>      - [Marlowe `Choice` construct](#marlowe-choice-construct)
>      - [Query context](#query-context)
>      - [Direct and reference queries](#direct-and-reference-queries)
>      - [Query structure](#query-structure)
>    - [Oracle request](#oracle-request)
>      - [The `Pay` construct](#the-pay-construct)
>      - [Minimal request](#minimal-request)
>      - [Request variations](#request-variations)
>        - [Split fee payment](#split-fee-payment)
>        - [Multiple choices](#multiple-choices)
>    - [Data usage in Marlowe](#data-usage-in-marlowe)
>    - [Request discoverability and response execution](#request-discoverability-and-response-execution)
>
> From that we can clearly see that we should cover in details:
> - Part 2: Marlowe `Choice` construct and `Pay` constructs
> - Part 3: What query means and where it will be located and stored
> - Part 4: How the request looks like and how to build it for example using TS-SDK
> - Part 5: How the data can be used in Marlowe and what are the limitations
> - Part 6: How to build a simple but fully functional bet contract using the protocol and TS-SDK

