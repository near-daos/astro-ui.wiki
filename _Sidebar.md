# Table of contents

# Astro App
[AstroDAO App](AstroDAO-App)
* [What is Astro?](AstroDAO-App#what-is-astro)
* [Idea](AstroDAO-App#idea)
* [Try it out](AstroDAO-App#try-it-out)

[Tech Stack](Tech-Stack)
* [Programming languages](Tech-Stack#programming-languages)
* [Frameworks](Tech-Stack#frameworks)
* [Servers](Tech-Stack#servers)
* [Databases](Tech-Stack#databases)
* [Test tools](Tech-Stack#test-tools)

[Architecture](Architecture)

# Entities
[DAOs](DAOs)
* [What is a DAO](DAOs#what-is-a-dao)
* [What do you need to create DAO?](DAOs#what-do-you-need-to-create-dao)

[Users](Users)
* [Not logged in "users"](https://github.com/near-daos/astro-ui/wiki/Users#not-logged-in-users)
* [Near wallet connected "users"](https://github.com/near-daos/astro-ui/wiki/Users#near-wallet-connected-users)
* [Members of a DAO](https://github.com/near-daos/astro-ui/wiki/Users#members-of-a-dao)

[Groups](Groups)
* [Why group members?](https://github.com/near-daos/astro-ui/wiki/Groups#why-group-members)
* [Creating a group](https://github.com/near-daos/astro-ui/wiki/Groups#creating-a-group)

[Proposals](Proposals)
* [Proposal Types](https://github.com/near-daos/astro-ui/wiki/Proposals#proposal-types)
* [Bonds and Grace period](https://github.com/near-daos/astro-ui/wiki/Proposals#bonds-and-grace-period)
  * [Bonds](https://github.com/near-daos/astro-ui/wiki/Proposals#bonds)
  * [Grace period](https://github.com/near-daos/astro-ui/wiki/Proposals#grace-period)

[Bounties](Bounties)
* [Who can propose bounty?](https://github.com/near-daos/astro-ui/wiki/Bounties#who-can-propose-bounty)
* [How bounty created?](https://github.com/near-daos/astro-ui/wiki/Bounties#how-bounty-created)
* [Who can take a bounty?](https://github.com/near-daos/astro-ui/wiki/Bounties#who-can-take-a-bounty)
* [Bounty rules](https://github.com/near-daos/astro-ui/wiki/Bounties#bounty-rules)
* [Bonds and Grace period](https://github.com/near-daos/astro-ui/wiki/Bounties#bonds-and-grace-period)
  * [Bonds](https://github.com/near-daos/astro-ui/wiki/Bounties#bonds)
  * [Grace period](https://github.com/near-daos/astro-ui/wiki/Bounties#grace-period)

[Treasury](Treasury)
  * [How to fill Treasury](https://github.com/near-daos/astro-ui/wiki/Treasury#how-to-fill-treasury)
* [Tokens](https://github.com/near-daos/astro-ui/wiki/Treasury#tokens)
  * [Fungible Tokens](https://github.com/near-daos/astro-ui/wiki/Treasury#fungible-tokens)
    * [Fungible Token Core Standard](https://github.com/near-daos/astro-ui/wiki/Treasury#fungible-token-core-standard)
    * [Fungible Token Metadata](https://github.com/near-daos/astro-ui/wiki/Treasury#fungible-token-metadata)
      * [Motivation](https://github.com/near-daos/astro-ui/wiki/Treasury#motivation)
      * [Guide-level explanation](https://github.com/near-daos/astro-ui/wiki/Treasury#guide-level-explanation)

  * [Non Fungible Tokens](https://github.com/near-daos/astro-ui/wiki/Treasury#non-fungible-tokens)
    * [Non-Fungible Token Core Standard](https://github.com/near-daos/astro-ui/wiki/Treasury#non-fungible-token-core-standard)
    * [Fungible Token Metadata](https://github.com/near-daos/astro-ui/wiki/Treasury#non-fungible-token-metadata)
      * [Motivation](https://github.com/near-daos/astro-ui/wiki/Treasury#motivation-1)
      * [Interface](https://github.com/near-daos/astro-ui/wiki/Treasury#interface)

[Storage](Storage)
* [Example scenarios](https://github.com/near-daos/astro-ui/wiki/Storage#example-scenarios)
  * [Fungible Token Contract](https://github.com/near-daos/astro-ui/wiki/Fungible-Token-Contract)
    1. [Account pays own registration fee](https://github.com/near-daos/astro-ui/wiki/Fungible-Token-Contract#1-account-pays-own-registration-fee)
    2. [Account pays for another account's storage](https://github.com/near-daos/astro-ui/wiki/Fungible-Token-Contract#2-account-pays-for-another-accounts-storage)
    3. [Unnecessary attempt to register already-registered account](https://github.com/near-daos/astro-ui/wiki/Fungible-Token-Contract#3-unnecessary-attempt-to-register-already-registered-account)
    4. [Account force-closes registration](https://github.com/near-daos/astro-ui/wiki/Fungible-Token-Contract#4-account-force-closes-registration)
    5. [Account gracefully closes registration](https://github.com/near-daos/astro-ui/wiki/Fungible-Token-Contract#5-account-gracefully-closes-registration)

  * [Social Media Contract](https://github.com/near-daos/astro-ui/wiki/Social-Media-Contract)
      1. [Account registers with social](https://github.com/near-daos/astro-ui/wiki/Social-Media-Contract#1-account-registers-with-social)
      2. [Unnecessary attempt to re-register using registration_only param](https://github.com/near-daos/astro-ui/wiki/Social-Media-Contract#2-unnecessary-attempt-to-re-register-using-registration_only-param)
      3. [Account increases storage deposit](https://github.com/near-daos/astro-ui/wiki/Social-Media-Contract#3-account-increases-storage-deposit)
      4. [Removing storage and reclaiming excess deposit](https://github.com/near-daos/astro-ui/wiki/Social-Media-Contract#4-removing-storage-and-reclaiming-excess-deposit)

# Processes
* [Transaction](Transaction)
  * [Transaction Processing]()
    * [Transaction](https://github.com/near-daos/astro-ui/wiki/Transaction#transaction)
    * [Action](https://github.com/near-daos/astro-ui/wiki/Transaction#action)
    * [Receipt](https://github.com/near-daos/astro-ui/wiki/Transaction#receipt)
    * [Atomicity](https://github.com/near-daos/astro-ui/wiki/Transaction#atomicity)
    * [Transaction Status](https://github.com/near-daos/astro-ui/wiki/Transaction#transaction-status)
    * [Finality](https://github.com/near-daos/astro-ui/wiki/Transaction#finality)

[Voting](Voting)
* [Voting Types](https://github.com/near-daos/astro-ui/wiki/Voting#voting-types)
* [Voting Process](https://github.com/near-daos/astro-ui/wiki/Voting#voting-process)
* [Voting Policy](https://github.com/near-daos/astro-ui/wiki/Voting#voting-policy)
* [Voting Rules](https://github.com/near-daos/astro-ui/wiki/Voting#voting-rules)

[Completing a Bounty](https://github.com/near-daos/astro-ui/wiki/Completing-a-Bounty)
* [Claiming bounty](https://github.com/near-daos/astro-ui/wiki/Completing-a-Bounty#claiming-bounty)
* [Completing a bounty claim](https://github.com/near-daos/astro-ui/wiki/Completing-a-Bounty#completing-a-bounty-claim)
* [Completing a Bounty](https://github.com/near-daos/astro-ui/wiki/Completing-a-Bounty#completing-a-bounty)

[Lockup Contracts Delegation](https://github.com/near-daos/astro-ui/wiki/Lockup-Contracts-Delegation)
* [Deposit and stake the tokens](https://github.com/near-daos/astro-ui/wiki/Lockup-Contracts-Delegation#deposit-and-stake-the-tokens)
* [Unstake and withdraw your lockup tokens](https://github.com/near-daos/astro-ui/wiki/Lockup-Contracts-Delegation#unstake-and-withdraw-your-lockup-tokens)
* [Staking Pool Delegation](https://github.com/near-daos/astro-ui/wiki/Lockup-Contracts-Delegation#staking-pool-delegation)

[Search](Search)
* [How to start Search](https://github.com/near-daos/astro-ui/wiki/Search#how-to-start-search)


# Tips and Tricks
* [Use Cases](https://github.com/near-daos/astro-ui/wiki/Use-cases)
  * [Why start a DAO?](https://github.com/near-daos/astro-ui/wiki/Use-cases#why-start-a-dao)


# Ecosystem
[NEAR](NEAR)
* [What is a blockchain](https://github.com/near-daos/astro-ui/wiki/NEAR#what-is-a-blockchain)
* [What is NEAR blockchain?](https://github.com/near-daos/astro-ui/wiki/NEAR#what-is-near-blockchain)
* [Why NEAR?](https://github.com/near-daos/astro-ui/wiki/NEAR#why-near)

[Smart Contract](https://github.com/near-daos/astro-ui/wiki/Smart-Contract)
* [How Smart Contracts Work](https://github.com/near-daos/astro-ui/wiki/Smart-Contract#how-smart-contracts-work)
* [Sputnik DAO Contracts](https://github.com/near-daos/astro-ui/wiki/Smart-Contract#sputnik-dao-contracts)
* [Astro DAO and Sputnik DAO Smart contracts](https://github.com/near-daos/astro-ui/wiki/Smart-Contract#astro-dao-and-sputnik-dao-smart-contracts)

[NEAR CLI](https://github.com/near-daos/astro-ui/wiki/NEAR-CLI)
* [Astro NEAR CLI Guide](https://github.com/near-daos/astro-ui/wiki/NEAR-CLI#astro-near-cli-guide)
  * [General info](https://github.com/near-daos/astro-ui/wiki/NEAR-CLI#general-info)
  * [Examples](https://github.com/near-daos/astro-ui/wiki/NEAR-CLI#examples)
  * [Initial setup](https://github.com/near-daos/astro-ui/wiki/NEAR-CLI#initial-setup)

[Gas](Gas)
* [Thinking in gas](https://github.com/near-daos/astro-ui/wiki/Gas#thinking-in-gas)
* [What's the price of gas right now?](https://github.com/near-daos/astro-ui/wiki/Gas#whats-the-price-of-gas-right-now)

[Bond](Bond)