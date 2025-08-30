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
