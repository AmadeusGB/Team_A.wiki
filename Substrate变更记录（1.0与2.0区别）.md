Last updated: 13/09/19

* Breaking changes:
> Enable CORS checks: #2248 #2291

> Constify storage values and type parameter: #2565 #2883 #2975 #3112 #3093 #3191

> Light client friendly events: #2491

> New sessions module & remove consensus module: #2802

> Transaction Dispatch Info / Weight: #2799

> Implement a proper generic resolution in decl_storage!: #2913

> Make privileged functions explicitly use origin: #3045

> Remove ./scripts/build.sh: #2868 #3057 #3195

> Extensible transactions (and tips): #3102 #3229

> Signed transactions now have affinity with runtime versions: #3430

> Use BABE instead of AuRa in node: #3171 #3211

> Include Genesis hash in extrinsic v3 format: #3286

> Refactor key management: #3296

> Custom runtime module errors: #3433

> Service factory refactor: #3382

> Simplify deposit_event declaration in decl_module: #3506

> srml_support storage reorganize: #3344

* Regression:

>  Session length and sessions per era is no longer configurable: #2878

* Improvements:

> Better arithmetic and integer type handing: #2205 #2501 #2602 #2889

> Improved economic model implementation: #2912 #2854 #2882

> Use milliseconds for timestamp resolution: #3210

> Update to schnorrkel 0.8.0: #3267

> Use optimized append and len storage methods in SRML: #3071

*New major features:

> Offline worker

> BABE consensus

> babe: Introduce secondary slots (Aurababeous): #3380

> Polite Grandpa

> Contract state rent system: #2230 #2502

> Inherent digests: #2466

> Weight annotation: #3157

> Submit (& sign) extrinsics from the runtime: #3514

> Consensus: Proof of Work: #3473

* New minor features:

> CLI --ws-max-connections: #2632

> CLI --grandpa-voter: #3018

> CLI --execution-all: #3098

> RPC author_removeExtrinsic: #2732

> RPC author_insertKey: #3296

> RPC author_rotateKeys: #3337

> RPC account_nextIndex / Able to implement custom RPC: #3109

> RPC contracts_call for calling a contract: #3563

> RPC rpc_methods to get all RPC methods: #3613

> Subkey support 24-word phrases: #2827

> Allow where bounds on decl_module! and decl_storage!: #3000

> Allow sub accounts to be derived from an TypeId: #3039

> GenericAsset module: #2790

> Technical Committee: #3041

> SS58 versioning (Network IDs): #3147

> Introduce srml-im-online: #3079

> Pause/resume current authority set: #3068

> Expose instancing in metadata: #3188

> Declare and implement authorities endpoint: #3207

> Decouple Phragmen from Staking: #3498

> Introduce srml/scored-pool: #3381

> srml/authority-discovery: Introduce srml module to sign and verify: #3385

> Sudo can dispatch from an account: #3604

* Other changes:

> BABE

> Polite Grandpa

> Peer Set Manager for p2p reputation management

> TrieDB improvements

> Transaction factory: #2481

> Rust JSON RPC client generation: #2778

> srml-contract renamed to srml-contracts: #2905

> Contract storage limit: #3126

> Forbid declaration of float types in contracts: #3234

> srml-contracts: Deferred actions #3255

> srml-contracts: Contract calls/instantiations to return exit statuses: #3320

> Update to parity-scale-codec: #3232

> Set uncles inherent: #3317

> Pluralise newHead RPC subscription: #3463

> polkadot.js

'''
Changelog: https://github.com/polkadot-js/api/blob/master/CHANGELOG.md

Upgrade guide: https://github.com/polkadot-js/api/blob/master/UPGRADING.md
'''