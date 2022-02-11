# Table of contents

### Astro App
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
* [Not logged in "users"](Users#not-logged-in-users)
* [Near wallet connected "users"](Users#near-wallet-connected-users)
* [Members of a DAO](Users#members-of-a-dao)

[Groups](Groups)
* [Why group members?](Groups#why-group-members)
* [Creating a group](Groups#creating-a-group)

[Proposals](Proposals)
* [Proposal Types](Proposals#proposal-types)
* [Bonds and Grace period](Proposals#bonds-and-grace-period)
  * [Bonds](Proposals#bonds)
  * [Grace period](Proposals#grace-period)

[Bounties](Bounties)
* [Who can propose bounty?](Bounties#who-can-propose-bounty)
* [How bounty created?](Bounties#how-bounty-created)
* [Who can take a bounty?](Bounties#who-can-take-a-bounty)
* [Bounty rules](Bounties#bounty-rules)
* [Bonds and Grace period](Bounties#bonds-and-grace-period)
  * [Bonds](Bounties#bonds)
  * [Grace period](Bounties#grace-period)

[Treasury](Treasury)
  * [How to fill Treasury](Treasury#how-to-fill-treasury)
* [Tokens](Treasury#tokens)
  * [Fungible Tokens](Treasury#fungible-tokens)
    * [Fungible Token Core Standard](Treasury#fungible-token-core-standard)
    * [Fungible Token Metadata](Treasury#fungible-token-metadata)
      * [Motivation](Treasury#motivation)
      * [Guide-level explanation](Treasury#guide-level-explanation)

  * [Non Fungible Tokens](Treasury#non-fungible-tokens)
    * [Non-Fungible Token Core Standard](Treasury#non-fungible-token-core-standard)
    * [Fungible Token Metadata](Treasury#non-fungible-token-metadata)
      * [Motivation](Treasury#motivation-1)
      * [Interface](Treasury#interface)

[Storage](Storage)
* [Example scenarios](Storage#example-scenarios)
  * [Fungible Token Contract](Fungible-Token-Contract)
    1. [Account pays own registration fee](Fungible-Token-Contract#1-account-pays-own-registration-fee)
    2. [Account pays for another account's storage](Fungible-Token-Contract#2-account-pays-for-another-accounts-storage)
    3. [Unnecessary attempt to register already-registered account](Fungible-Token-Contract#3-unnecessary-attempt-to-register-already-registered-account)
    4. [Account force-closes registration](Fungible-Token-Contract#4-account-force-closes-registration)
    5. [Account gracefully closes registration](Fungible-Token-Contract#5-account-gracefully-closes-registration)

  * [Social Media Contract](Social-Media-Contract)
      1. [Account registers with social](Social-Media-Contract#1-account-registers-with-social)
      2. [Unnecessary attempt to re-register using registration_only param](Social-Media-Contract#2-unnecessary-attempt-to-re-register-using-registration_only-param)
      3. [Account increases storage deposit](Social-Media-Contract#3-account-increases-storage-deposit)
      4. [Removing storage and reclaiming excess deposit](Social-Media-Contract#4-removing-storage-and-reclaiming-excess-deposit)

# Processes
* [Transaction](Transaction)
  * [Transaction Processing]()
    * [Transaction](Transaction#transaction)
    * [Action](Transaction#action)
    * [Receipt](Transaction#receipt)
    * [Atomicity](Transaction#atomicity)
    * [Transaction Status](Transaction#transaction-status)
    * [Finality](Transaction#finality)

[Voting](Voting)
* [Voting Types](Voting#voting-types)
* [Voting Process](Voting#voting-process)
* [Voting Policy](Voting#voting-policy)
* [Voting Rules](Voting#voting-rules)

[Completing a Bounty](Completing-a-Bounty)
* [Claiming bounty](Completing-a-Bounty#claiming-bounty)
* [Completing a bounty claim](Completing-a-Bounty#completing-a-bounty-claim)
* [Completing a Bounty](Completing-a-Bounty#completing-a-bounty)

[Lockup Contracts Delegation](Lockup-Contracts-Delegation)
* [Deposit and stake the tokens](Lockup-Contracts-Delegation#deposit-and-stake-the-tokens)
* [Unstake and withdraw your lockup tokens](Lockup-Contracts-Delegation#unstake-and-withdraw-your-lockup-tokens)
* [Staking Pool Delegation](Lockup-Contracts-Delegation#staking-pool-delegation)

[Search](Search)
* [How to start Search](Search#how-to-start-search)


# Tips and Tricks
* [Use Cases](Use-cases)
  * [Why start a DAO?](Use-cases#why-start-a-dao)


# Ecosystem
[NEAR](NEAR)
* [What is a blockchain](NEAR#what-is-a-blockchain)
* [What is NEAR blockchain?](NEAR#what-is-near-blockchain)
* [Why NEAR?](NEAR#why-near)

[Smart Contract](Smart-Contract)
* [How Smart Contracts Work](Smart-Contract#how-smart-contracts-work)
* [Sputnik DAO Contracts](Smart-Contract#sputnik-dao-contracts)
* [Astro DAO and Sputnik DAO Smart contracts](Smart-Contract#astro-dao-and-sputnik-dao-smart-contracts)

[NEAR CLI](NEAR-CLI)
* [Astro NEAR CLI Guide](NEAR-CLI#astro-near-cli-guide)
  * [General info](NEAR-CLI#general-info)
  * [Examples](NEAR-CLI#examples)
  * [Initial setup](NEAR-CLI#initial-setup)

[Gas](Gas)
* [Thinking in gas](Gas#thinking-in-gas)
* [What's the price of gas right now?](Gas#whats-the-price-of-gas-right-now)

[Bond](Bond)