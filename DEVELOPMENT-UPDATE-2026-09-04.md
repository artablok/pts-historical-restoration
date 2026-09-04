# PTS Development Update — September 4, 2026

Today we completed another important stage of the PTS Production and Wallet Core development.

## PTS Production Network

The PTS Production blockchain continues to operate successfully after the initial launch.

Current production validation confirms:

- Production chain is running and producing blocks continuously
- 10-second block interval
- 101 active delegates
- 100% delegate participation observed during health checks
- Production genesis supply remains unchanged at 176,359,437.874154 PTS
- Production explorer is connected to the live Production network
- Separate producer and public RPC/seed node roles are operational
- Production network remained stable during overnight monitoring

The current network is still considered bootstrap infrastructure and should not yet be described as a fully decentralized public network.

## PTS Wallet Core

Development continued on the independent non-custodial PTS Wallet Core.

The wallet now supports:

- Local private-key generation
- Encrypted local wallet storage
- WIF private-key import
- PTS address generation
- Live blockchain status queries
- Balance queries
- Transaction construction
- Local transaction signing
- Transaction validation workflow
- Explicit broadcast confirmation
- Historical genesis claim discovery
- Historical claim transaction construction

Private keys remain local and are not transmitted to the public API.

## Historical PTS Claim Compatibility

A major focus today was compatibility with historical PTS genesis allocations.

We verified the historical claim mechanism directly against the native PTS consensus implementation.

The consensus supports five possible ownership representations for historical keys:

1. Native PTS address derived from the public key
2. Legacy uncompressed address, version 56
3. Legacy compressed address, version 56
4. Legacy uncompressed address, version 0
5. Legacy compressed address, version 0

### Native C++ ↔ Python Verification

A dedicated native C++ golden-vector utility was added to the PTS source tree.

Using a synthetic test-only private key, we compared the native implementation against the new Python Wallet Core implementation.

Results:

- Legacy compressed/version-56 address: PASS
- Legacy uncompressed/version-56 address: PASS
- Legacy compressed/version-0 address: PASS
- Legacy uncompressed/version-0 address: PASS

Result:

**4/4 legacy address vectors matched the native PTS implementation exactly.**

We then reproduced the internal PTS ownership conversion used by consensus:

`address(pts_address(...))`

The Python implementation was independently compared against native C++.

Results:

- Internal owner vector #1: PASS
- Internal owner vector #2: PASS
- Internal owner vector #3: PASS
- Internal owner vector #4: PASS

Result:

**4/4 internal owner vectors matched the native implementation exactly.**

## Historical Owner Verification

Wallet Core now contains logic capable of generating all five ownership candidates accepted by the historical PTS claim consensus.

Synthetic compatibility tests confirmed:

- 5 ownership candidates generated
- 5 unique ownership candidates
- All valid candidates accepted
- An unrelated private key correctly rejected

This provides the foundation for a local safety check before historical claim transaction construction.

The next step is to integrate this verification into `claim-build`, so an incorrect historical private key is rejected locally before claim signing or broadcasting.

## Historical WIF Compatibility

Historical PTS WIF handling was also verified against the native implementation.

Wallet Core supports:

- Standard double-SHA256 WIF checksum
- Legacy single-SHA256 checksum accepted by the historical implementation
- Invalid checksum rejection

Synthetic native/Python WIF vectors matched successfully.

## Historical Claim Serialization

The historical claim serialization format has been independently reproduced.

Native C++ and Python implementations agree on:

- Production chain-ID conversion used by the legacy claim digest
- New public-key serialization
- Historical claim digest
- `withdraw_with_pts` binary layout
- 98-byte claim payload structure

Native C++ ↔ Python golden-vector verification passed.

## Automated Tests

The Wallet Core automated test suite currently contains 14 unittest tests.

Latest result:

`Ran 14 tests — OK`

Additional native C++ golden-vector tests are being used to verify compatibility with the original consensus implementation.

## Security

No real historical private key was used during today's compatibility testing.

All native/Python golden-vector tests used synthetic test-only cryptographic material.

No historical claim transaction was broadcast.

No Production user transaction was created as part of these tests.

## Next Development Stage

Next tasks:

- Integrate historical-owner verification into `claim-build`
- Reject incorrect historical WIF before signing
- Align claim fees with live Production relay-fee policy
- Complete no-broadcast historical claim construction testing
- Add Production-native consensus validation
- Perform the first controlled PTS Production user transaction
- Verify transaction inclusion in a Production block
- Verify transaction visibility in the PTS Production Explorer

---

PTS is an independent open-source continuation of the ProtoShares/PTS blockchain technology.
