# EthAuditor — False Positives & Reclassified Diffs

**Generated at**: 2026-07-27T19:54:36.252096+00:00

This file contains B-class diffs that were **rejected** or **reclassified** during Phase 3 verification. They are excluded from the main Audit Diff Report.

## Rejected Diffs (293)

These diffs were determined to be **false positives** — code evidence shows the claimed divergence does not exist.

### FP-1: checkpoint_sync / checkpoint_sync.initial

- **Guard**: `IsWeakSubjectivityCheckpointConfigured`
- **Original Severity**: CRITICAL
- **Description**: State category `initial` in workflow `checkpoint_sync` exists in prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityCheckpointConfigured' is PRESENT in all deviating clients (teku).

### FP-2: checkpoint_sync / checkpoint_sync.initial

- **Guard**: `IsWeakSubjectivityCheckpointMissing`
- **Original Severity**: CRITICAL
- **Description**: State category `initial` in workflow `checkpoint_sync` exists in prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityCheckpointMissing' is PRESENT in all deviating clients (teku).

### FP-3: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsWeakSubjectivityCheckpointConfigured`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsWeakSubjectivityCheckpointConfigured) present in lighthouse but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityCheckpointConfigured' is PRESENT in all deviating clients (lighthouse).

### FP-4: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsWeakSubjectivityRootMalformed`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsWeakSubjectivityRootMalformed) present in lighthouse but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityRootMalformed' is PRESENT in all deviating clients (lighthouse).

### FP-5: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsForwardSynced`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsForwardSynced) present in lighthouse but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsForwardSynced' is PRESENT in all deviating clients (lighthouse).

### FP-6: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsCustodyBackFillStatePending`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsCustodyBackFillStatePending) present in lighthouse but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsCustodyBackFillStatePending' is PRESENT in all deviating clients (lighthouse).

### FP-7: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsForkDenebOrLater`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsForkDenebOrLater) present in lighthouse but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsForkDenebOrLater' is PRESENT in all deviating clients (lighthouse).

### FP-8: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsSlotAtGenesisSlot`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsSlotAtGenesisSlot) present in lighthouse but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsSlotAtGenesisSlot' is PRESENT in all deviating clients (lighthouse).

### FP-9: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsCustodyBackfillSyncCompleted`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsCustodyBackfillSyncCompleted) present in lighthouse but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsCustodyBackfillSyncCompleted' is PRESENT in all deviating clients (lighthouse).

### FP-10: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsBackfillSyncAbortedStatus`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsBackfillSyncAbortedStatus) present in lighthouse but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBackfillSyncAbortedStatus' is PRESENT in all deviating clients (lighthouse).

### FP-11: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsWeakSubjectivityAlreadyVerified`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsWeakSubjectivityAlreadyVerified) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityAlreadyVerified' is PRESENT in all deviating clients (prysm).

### FP-12: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsWeakSubjectivityAlreadyVerified`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsWeakSubjectivityAlreadyVerified) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityAlreadyVerified' is PRESENT in all deviating clients (prysm).

### FP-13: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsHistoricalStateDatastoreDisabled`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsHistoricalStateDatastoreDisabled) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsHistoricalStateDatastoreDisabled' is PRESENT in all deviating clients (prysm).

### FP-14: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsApiNon200Response`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsApiNon200Response) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsApiNon200Response' is PRESENT in all deviating clients (prysm).

### FP-15: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsStateRootMismatch`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsStateRootMismatch) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsStateRootMismatch' is PRESENT in all deviating clients (prysm).

### FP-16: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsChainToSyncSelected`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsChainToSyncSelected) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsChainToSyncSelected' is PRESENT in all deviating clients (prysm).

### FP-17: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsNetworkStateNotRunning`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsNetworkStateNotRunning) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsNetworkStateNotRunning' is PRESENT in all deviating clients (prysm).

### FP-18: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsGenesisSync`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsGenesisSync) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsGenesisSync' is PRESENT in all deviating clients (prysm).

### FP-19: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsFinalizedCheckpointPresent`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsFinalizedCheckpointPresent) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsFinalizedCheckpointPresent' is PRESENT in all deviating clients (prysm).

### FP-20: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsFinalizedCheckpointPresent`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsFinalizedCheckpointPresent) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsFinalizedCheckpointPresent' is PRESENT in all deviating clients (prysm).

### FP-21: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `HasNoLastBackSyncedBlock`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, HasNoLastBackSyncedBlock) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'HasNoLastBackSyncedBlock' is PRESENT in all deviating clients (prysm).

### FP-22: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsBackfillSyncAborted`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsBackfillSyncAborted) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBackfillSyncAborted' is PRESENT in all deviating clients (prysm).

### FP-23: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsSlotAtGenesisSlot`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsSlotAtGenesisSlot) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsSlotAtGenesisSlot' is PRESENT in all deviating clients (prysm).

### FP-24: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsCustodyBackfillAtGenesisSlot`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsCustodyBackfillAtGenesisSlot) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsCustodyBackfillAtGenesisSlot' is PRESENT in all deviating clients (prysm).

### FP-25: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsNoPeersAvailable`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsNoPeersAvailable) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsNoPeersAvailable' is PRESENT in all deviating clients (prysm).

### FP-26: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsInsufficientSuitablePeers`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsInsufficientSuitablePeers) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsInsufficientSuitablePeers' is PRESENT in all deviating clients (prysm).

### FP-27: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsBatchDownloading`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsBatchDownloading) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBatchDownloading' is PRESENT in all deviating clients (prysm).

### FP-28: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsContainsBlock`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsContainsBlock) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsContainsBlock' is PRESENT in all deviating clients (prysm).

### FP-29: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsBatchWithNoResults`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsBatchWithNoResults) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBatchWithNoResults' is PRESENT in all deviating clients (prysm).

### FP-30: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsPeerFinalizedCheckpointAtOrAboveRequiredCheckpoint`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsPeerFinalizedCheckpointAtOrAboveRequiredCheckpoint) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPeerFinalizedCheckpointAtOrAboveRequiredCheckpoint' is PRESENT in all deviating clients (prysm).

### FP-31: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsBatchHistoricalComplete`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsBatchHistoricalComplete) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBatchHistoricalComplete' is PRESENT in all deviating clients (prysm).

### FP-32: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsBatchHistoricalComplete`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsBatchHistoricalComplete) present in lodestar but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBatchHistoricalComplete' is PRESENT in all deviating clients (prysm).

### FP-33: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsCheckpointBlockAndStatePathSpecified`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsCheckpointBlockAndStatePathSpecified) present in prysm but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsCheckpointBlockAndStatePathSpecified' is PRESENT in all deviating clients (prysm).

### FP-34: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsCheckpointBlockPathWithoutStatePath`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsCheckpointBlockPathWithoutStatePath) present in prysm but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsCheckpointBlockPathWithoutStatePath' is PRESENT in all deviating clients (prysm).

### FP-35: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsCheckpointStatePathWithoutBlockPath`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsCheckpointStatePathWithoutBlockPath) present in prysm but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsCheckpointStatePathWithoutBlockPath' is PRESENT in all deviating clients (prysm).

### FP-36: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsNoCheckpointSourceSpecified`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsNoCheckpointSourceSpecified) present in prysm but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsNoCheckpointSourceSpecified' is PRESENT in all deviating clients (prysm).

### FP-37: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsForwardSynced`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsForwardSynced) present in prysm but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsForwardSynced' is PRESENT in all deviating clients (prysm).

### FP-38: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsBelowGenesisSlotForBackfill`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsBelowGenesisSlotForBackfill) present in prysm but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBelowGenesisSlotForBackfill' is PRESENT in all deviating clients (prysm).

### FP-39: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsBackSyncDefaultMode`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsBackSyncDefaultMode) present in prysm but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBackSyncDefaultMode' is PRESENT in all deviating clients (prysm).

### FP-40: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsBackFillStateFailed`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsBackFillStateFailed) present in prysm but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBackFillStateFailed' is PRESENT in all deviating clients (prysm).

### FP-41: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsCustodyBackFillStatePending`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsCustodyBackFillStatePending) present in prysm but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsCustodyBackFillStatePending' is PRESENT in all deviating clients (prysm).

### FP-42: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsWeakSubjectivityAlreadyVerified`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsWeakSubjectivityAlreadyVerified) present in lodestar but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityAlreadyVerified' is PRESENT in all deviating clients (teku).

### FP-43: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsWeakSubjectivityAlreadyVerified`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsWeakSubjectivityAlreadyVerified) present in lodestar but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityAlreadyVerified' is PRESENT in all deviating clients (teku).

### FP-44: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsHistoricalStateDatastoreDisabled`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsHistoricalStateDatastoreDisabled) present in lodestar but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsHistoricalStateDatastoreDisabled' is PRESENT in all deviating clients (teku).

### FP-45: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsBackfillNotEnabled`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsBackfillNotEnabled) present in lodestar but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBackfillNotEnabled' is PRESENT in all deviating clients (teku).

### FP-46: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsWeakSubjectivityCheckpointMissing`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsWeakSubjectivityCheckpointMissing) present in teku but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityCheckpointMissing' is PRESENT in all deviating clients (teku).

### FP-47: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsApiNon200Response`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsApiNon200Response) present in teku but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsApiNon200Response' is PRESENT in all deviating clients (teku).

### FP-48: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsGenesisSync`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsGenesisSync) present in teku but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsGenesisSync' is PRESENT in all deviating clients (teku).

### FP-49: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsForwardSynced`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsForwardSynced) present in teku but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsForwardSynced' is PRESENT in all deviating clients (teku).

### FP-50: checkpoint_sync / checkpoint_sync.mode

- **Guard**: `IsMultiPeerSyncEnabled`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, mode, IsMultiPeerSyncEnabled) present in teku but no equivalent in lodestar.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsMultiPeerSyncEnabled' is PRESENT in all deviating clients (teku).

### FP-51: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsApiNon200Response`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, network, IsApiNon200Response) present in lighthouse but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsApiNon200Response' is PRESENT in all deviating clients (lighthouse).

### FP-52: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsCheckpointStateCacheHit`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, network, IsCheckpointStateCacheHit) present in lighthouse but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsCheckpointStateCacheHit' is PRESENT in all deviating clients (lighthouse).

### FP-53: checkpoint_sync / checkpoint_sync.network

- **Guard**: `IsWeakSubjectivityCheckpointConfigured`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, network, IsWeakSubjectivityCheckpointConfigured) present in lighthouse but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityCheckpointConfigured' is PRESENT in all deviating clients (lighthouse).

### FP-54: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsAnchorNotOnEpochBoundary`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, state, IsAnchorNotOnEpochBoundary) present in lighthouse but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAnchorNotOnEpochBoundary' is PRESENT in all deviating clients (lighthouse).

### FP-55: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsStateRootMismatchWithWeakSubjectivityCheckpoint`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, state, IsStateRootMismatchWithWeakSubjectivityCheckpoint) present in lighthouse but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsStateRootMismatchWithWeakSubjectivityCheckpoint' is PRESENT in all deviating clients (lighthouse).

### FP-56: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsForkDenebOrLater`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, state, IsForkDenebOrLater) present in lighthouse but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsForkDenebOrLater' is PRESENT in all deviating clients (lighthouse).

### FP-57: checkpoint_sync / checkpoint_sync.state

- **Guard**: `IsAnchorStateGenesisSlot`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, state, IsAnchorStateGenesisSlot) present in teku but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAnchorStateGenesisSlot' is PRESENT in all deviating clients (teku).

### FP-58: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsWeakSubjectivityCheckpointConfigured`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, validation, IsWeakSubjectivityCheckpointConfigured) present in teku but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityCheckpointConfigured' is PRESENT in all deviating clients (prysm).

### FP-59: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsFinalizedCheckpointNotNewer`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, validation, IsFinalizedCheckpointNotNewer) present in teku but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsFinalizedCheckpointNotNewer' is PRESENT in all deviating clients (prysm).

### FP-60: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsBackfillNotEnabled`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, validation, IsBackfillNotEnabled) present in teku but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBackfillNotEnabled' is PRESENT in all deviating clients (prysm).

### FP-61: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsWeakSubjectivityCheckpointMissing`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, validation, IsWeakSubjectivityCheckpointMissing) present in teku but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityCheckpointMissing' is PRESENT in all deviating clients (prysm).

### FP-62: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsPriorToWSCheckpoint`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, validation, IsPriorToWSCheckpoint) present in teku but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPriorToWSCheckpoint' is PRESENT in all deviating clients (prysm).

### FP-63: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsWeakSubjectivityCheckpointConfigured`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, validation, IsWeakSubjectivityCheckpointConfigured) present in teku but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityCheckpointConfigured' is PRESENT in all deviating clients (prysm).

### FP-64: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsWeakSubjectivityApiNotSupported`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, validation, IsWeakSubjectivityApiNotSupported) present in teku but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityApiNotSupported' is PRESENT in all deviating clients (prysm).

### FP-65: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsWeakSubjectivityCheckpointConfigured`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, validation, IsWeakSubjectivityCheckpointConfigured) present in teku but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityCheckpointConfigured' is PRESENT in all deviating clients (prysm).

### FP-66: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsFinalizedCheckpointNotNewer`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, validation, IsFinalizedCheckpointNotNewer) present in teku but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsFinalizedCheckpointNotNewer' is PRESENT in all deviating clients (prysm).

### FP-67: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsWeakSubjectivityCheckpointConfigured`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, validation, IsWeakSubjectivityCheckpointConfigured) present in teku but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityCheckpointConfigured' is PRESENT in all deviating clients (prysm).

### FP-68: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsWeakSubjectivityNotEnabled`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, validation, IsWeakSubjectivityNotEnabled) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityNotEnabled' is PRESENT in all deviating clients (prysm).

### FP-69: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsCheckpointEpochAheadOfJustified`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, validation, IsCheckpointEpochAheadOfJustified) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsCheckpointEpochAheadOfJustified' is PRESENT in all deviating clients (prysm).

### FP-70: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsBlockRootMissingFromDb`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, validation, IsBlockRootMissingFromDb) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBlockRootMissingFromDb' is PRESENT in all deviating clients (prysm).

### FP-71: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsBlockRootsRetrievalError`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, validation, IsBlockRootsRetrievalError) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBlockRootsRetrievalError' is PRESENT in all deviating clients (prysm).

### FP-72: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsWeakSubjectivityRootMismatch`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, validation, IsWeakSubjectivityRootMismatch) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityRootMismatch' is PRESENT in all deviating clients (prysm).

### FP-73: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsWeakSubjectivityCheckPassed`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, validation, IsWeakSubjectivityCheckPassed) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityCheckPassed' is PRESENT in all deviating clients (prysm).

### FP-74: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsWeakSubjectivityCheckpointNil`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, validation, IsWeakSubjectivityCheckpointNil) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityCheckpointNil' is PRESENT in all deviating clients (prysm).

### FP-75: checkpoint_sync / checkpoint_sync.validation

- **Guard**: `IsWeakSubjectivityPeriodExceeded`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, validation, IsWeakSubjectivityPeriodExceeded) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityPeriodExceeded' is PRESENT in all deviating clients (prysm).

### FP-76: checkpoint_sync / checkpoint_sync.fork

- **Guard**: `IsWeakSubjectivityCheckpointConfigured`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, fork, IsWeakSubjectivityCheckpointConfigured) present in lighthouse but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityCheckpointConfigured' is PRESENT in all deviating clients (prysm).

### FP-77: checkpoint_sync / checkpoint_sync.fork

- **Guard**: `IsWeakSubjectivityCheckpointConfigured`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, fork, IsWeakSubjectivityCheckpointConfigured) present in lighthouse but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityCheckpointConfigured' is PRESENT in all deviating clients (prysm).

### FP-78: checkpoint_sync / checkpoint_sync.fork

- **Guard**: `IsAnchorNotOnEpochBoundary`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, fork, IsAnchorNotOnEpochBoundary) present in lighthouse but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAnchorNotOnEpochBoundary' is PRESENT in all deviating clients (prysm).

### FP-79: checkpoint_sync / checkpoint_sync.fork

- **Guard**: `IsWeakSubjectivityRootMalformed`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, fork, IsWeakSubjectivityRootMalformed) present in prysm but no equivalent in lighthouse.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityRootMalformed' is PRESENT in all deviating clients (prysm).

### FP-80: checkpoint_sync / checkpoint_sync.fork

- **Guard**: `IsStateLoadByRootError`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, fork, IsStateLoadByRootError) present in prysm but no equivalent in lighthouse.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsStateLoadByRootError' is PRESENT in all deviating clients (prysm).

### FP-81: checkpoint_sync / checkpoint_sync.fork

- **Guard**: `IsForkChoiceStrategyMissing`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, fork, IsForkChoiceStrategyMissing) present in teku but no equivalent in lighthouse.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsForkChoiceStrategyMissing' is PRESENT in all deviating clients (teku).

### FP-82: checkpoint_sync / checkpoint_sync.error

- **Guard**: `IsWeakSubjectivityCheckpointConfigured`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, error, IsWeakSubjectivityCheckpointConfigured) present in lighthouse but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsWeakSubjectivityCheckpointConfigured' is PRESENT in all deviating clients (lighthouse).

### FP-83: checkpoint_sync / checkpoint_sync.error

- **Guard**: `IsRequestRetryWithinMaxAttempts`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, error, IsRequestRetryWithinMaxAttempts) present in lighthouse but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsRequestRetryWithinMaxAttempts' is PRESENT in all deviating clients (lighthouse).

### FP-84: checkpoint_sync / checkpoint_sync.error

- **Guard**: `IsRetryAttemptsExhausted`
- **Original Severity**: MAJOR
- **Description**: Transition (checkpoint_sync, error, IsRetryAttemptsExhausted) present in lighthouse but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsRetryAttemptsExhausted' is PRESENT in all deviating clients (lighthouse).

### FP-85: checkpoint_sync / checkpoint_sync.peer

- **Guard**: `IsFinalizedCheckpointEpochEqual`
- **Original Severity**: CRITICAL
- **Description**: State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsFinalizedCheckpointEpochEqual' is PRESENT in all deviating clients (prysm).

### FP-86: checkpoint_sync / checkpoint_sync.peer

- **Guard**: `IsPeerFinalizedCheckpointBeforeRequiredCheckpointEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPeerFinalizedCheckpointBeforeRequiredCheckpointEpoch' is PRESENT in all deviating clients (prysm).

### FP-87: checkpoint_sync / checkpoint_sync.peer

- **Guard**: `IsPeerFinalizedCheckpointAtOrAboveRequiredCheckpoint`
- **Original Severity**: CRITICAL
- **Description**: State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPeerFinalizedCheckpointAtOrAboveRequiredCheckpoint' is PRESENT in all deviating clients (prysm).

### FP-88: checkpoint_sync / checkpoint_sync.peer

- **Guard**: `IsAnchorStateGenesisSlot`
- **Original Severity**: CRITICAL
- **Description**: State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAnchorStateGenesisSlot' is PRESENT in all deviating clients (prysm).

### FP-89: checkpoint_sync / checkpoint_sync.peer

- **Guard**: `IsStateRootMismatch`
- **Original Severity**: CRITICAL
- **Description**: State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsStateRootMismatch' is PRESENT in all deviating clients (prysm).

### FP-90: checkpoint_sync / checkpoint_sync.peer

- **Guard**: `IsFinalizedCheckpointEpochEqual`
- **Original Severity**: CRITICAL
- **Description**: State category `peer` in workflow `checkpoint_sync` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsFinalizedCheckpointEpochEqual' is PRESENT in all deviating clients (prysm).

### FP-91: attestation_generate / attestation_generate.time

- **Guard**: `IsAttestationDeadlineReached`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, time, IsAttestationDeadlineReached) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationDeadlineReached' is PRESENT in all deviating clients (prysm).

### FP-92: attestation_generate / attestation_generate.time

- **Guard**: `IsTooLateForAttestationCreation`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, time, IsTooLateForAttestationCreation) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsTooLateForAttestationCreation' is PRESENT in all deviating clients (prysm).

### FP-93: attestation_generate / attestation_generate.time

- **Guard**: `IsAttestationSlotBeforeCurrentSlot`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, time, IsAttestationSlotBeforeCurrentSlot) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationSlotBeforeCurrentSlot' is PRESENT in all deviating clients (prysm).

### FP-94: attestation_generate / attestation_generate.time

- **Guard**: `IsTooLateForAttestationCreation`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, time, IsTooLateForAttestationCreation) present in prysm but no equivalent in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsTooLateForAttestationCreation' is PRESENT in all deviating clients (prysm).

### FP-95: attestation_generate / attestation_generate.time

- **Guard**: `IsAttestationDeadlineReached`
- **Original Severity**: CRITICAL
- **Description**: State category `time` in workflow `attestation_generate` exists in grandine, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationDeadlineReached' is PRESENT in all deviating clients (teku).

### FP-96: attestation_generate / attestation_generate.time

- **Guard**: `IsTooLateForAttestationCreation`
- **Original Severity**: CRITICAL
- **Description**: State category `time` in workflow `attestation_generate` exists in grandine, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsTooLateForAttestationCreation' is PRESENT in all deviating clients (teku).

### FP-97: attestation_generate / attestation_generate.time

- **Guard**: `IsAttestationSlotBeforeCurrentSlot`
- **Original Severity**: CRITICAL
- **Description**: State category `time` in workflow `attestation_generate` exists in grandine, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationSlotBeforeCurrentSlot' is PRESENT in all deviating clients (teku).

### FP-98: attestation_generate / attestation_generate.validator

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: CRITICAL
- **Description**: State category `validator` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (teku).

### FP-99: attestation_generate / attestation_generate.validator

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `validator` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorSubmissionMissingForEpoch' is PRESENT in all deviating clients (teku).

### FP-100: attestation_generate / attestation_generate.validator

- **Guard**: `IsAttestationCommitteeCountExceedsMax`
- **Original Severity**: CRITICAL
- **Description**: State category `validator` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationCommitteeCountExceedsMax' is PRESENT in all deviating clients (teku).

### FP-101: attestation_generate / attestation_generate.validator

- **Guard**: `IsPostElectraForkEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `validator` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPostElectraForkEpoch' is PRESENT in all deviating clients (teku).

### FP-102: attestation_generate / attestation_generate.validator

- **Guard**: `IsAttestationPhase0`
- **Original Severity**: CRITICAL
- **Description**: State category `validator` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationPhase0' is PRESENT in all deviating clients (teku).

### FP-103: attestation_generate / attestation_generate.validator

- **Guard**: `IsAttestationSignatureVerificationFailedForSlasher`
- **Original Severity**: CRITICAL
- **Description**: State category `validator` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationSignatureVerificationFailedForSlasher' is PRESENT in all deviating clients (teku).

### FP-104: attestation_generate / attestation_generate.validator

- **Guard**: `IsAttestationSignatureVerificationFailedForSlasher`
- **Original Severity**: CRITICAL
- **Description**: State category `validator` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationSignatureVerificationFailedForSlasher' is PRESENT in all deviating clients (teku).

### FP-105: attestation_generate / attestation_generate.validator

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: CRITICAL
- **Description**: State category `validator` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (teku).

### FP-106: attestation_generate / attestation_generate.validator

- **Guard**: `IsPostElectraForkEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `validator` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPostElectraForkEpoch' is PRESENT in all deviating clients (teku).

### FP-107: attestation_generate / attestation_generate.validator

- **Guard**: `IsAttestationPhase0`
- **Original Severity**: CRITICAL
- **Description**: State category `validator` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationPhase0' is PRESENT in all deviating clients (teku).

### FP-108: attestation_generate / attestation_generate.validator

- **Guard**: `IsAttestationSignatureVerificationFailedForSlasher`
- **Original Severity**: CRITICAL
- **Description**: State category `validator` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationSignatureVerificationFailedForSlasher' is PRESENT in all deviating clients (teku).

### FP-109: attestation_generate / attestation_generate.network

- **Guard**: `IsApiNon200Response`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsApiNon200Response) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsApiNon200Response' is PRESENT in all deviating clients (teku).

### FP-110: attestation_generate / attestation_generate.network

- **Guard**: `IsApiNon200Response`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsApiNon200Response) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsApiNon200Response' is PRESENT in all deviating clients (teku).

### FP-111: attestation_generate / attestation_generate.network

- **Guard**: `IsNilBeaconBlockBody`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsNilBeaconBlockBody) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsNilBeaconBlockBody' is PRESENT in all deviating clients (teku).

### FP-112: attestation_generate / attestation_generate.network

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsProposerSignatureValid) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (teku).

### FP-113: attestation_generate / attestation_generate.network

- **Guard**: `IsPostElectraForkEpoch`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsPostElectraForkEpoch) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPostElectraForkEpoch' is PRESENT in all deviating clients (teku).

### FP-114: attestation_generate / attestation_generate.network

- **Guard**: `IsAttestationPhase0`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsAttestationPhase0) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationPhase0' is PRESENT in all deviating clients (teku).

### FP-115: attestation_generate / attestation_generate.network

- **Guard**: `IsSendToValidatorFailed`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsSendToValidatorFailed) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsSendToValidatorFailed' is PRESENT in all deviating clients (teku).

### FP-116: attestation_generate / attestation_generate.network

- **Guard**: `IsAttestationSignatureVerificationFailedForSlasher`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsAttestationSignatureVerificationFailedForSlasher) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationSignatureVerificationFailedForSlasher' is PRESENT in all deviating clients (teku).

### FP-117: attestation_generate / attestation_generate.network

- **Guard**: `IsPostElectraForkEpoch`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsPostElectraForkEpoch) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPostElectraForkEpoch' is PRESENT in all deviating clients (teku).

### FP-118: attestation_generate / attestation_generate.network

- **Guard**: `IsAttestationPhase0`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsAttestationPhase0) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationPhase0' is PRESENT in all deviating clients (teku).

### FP-119: attestation_generate / attestation_generate.network

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsProposerSignatureValid) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (teku).

### FP-120: attestation_generate / attestation_generate.network

- **Guard**: `IsRpcErrorSyncRequest`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsRpcErrorSyncRequest) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsRpcErrorSyncRequest' is PRESENT in all deviating clients (teku).

### FP-121: attestation_generate / attestation_generate.network

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsProposerSignatureValid) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (teku).

### FP-122: attestation_generate / attestation_generate.network

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsProposerSignatureValid) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (teku).

### FP-123: attestation_generate / attestation_generate.network

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsProposerSignatureValid) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (teku).

### FP-124: attestation_generate / attestation_generate.network

- **Guard**: `IsUnknownForkDigest`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsUnknownForkDigest) present in prysm but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsUnknownForkDigest' is PRESENT in all deviating clients (teku).

### FP-125: attestation_generate / attestation_generate.network

- **Guard**: `IsApiNon200Response`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsApiNon200Response) present in teku but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsApiNon200Response' is PRESENT in all deviating clients (teku).

### FP-126: attestation_generate / attestation_generate.network

- **Guard**: `IsRequestRetryWithinMaxAttempts`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsRequestRetryWithinMaxAttempts) present in teku but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsRequestRetryWithinMaxAttempts' is PRESENT in all deviating clients (teku).

### FP-127: attestation_generate / attestation_generate.network

- **Guard**: `IsRequestNotInAbortableState`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsRequestNotInAbortableState) present in teku but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsRequestNotInAbortableState' is PRESENT in all deviating clients (teku).

### FP-128: attestation_generate / attestation_generate.network

- **Guard**: `IsBlockImportSuccessful`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsBlockImportSuccessful) present in teku but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBlockImportSuccessful' is PRESENT in all deviating clients (teku).

### FP-129: attestation_generate / attestation_generate.network

- **Guard**: `IsGossipsubMessageProcessingDelayed`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsGossipsubMessageProcessingDelayed) present in teku but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsGossipsubMessageProcessingDelayed' is PRESENT in all deviating clients (teku).

### FP-130: attestation_generate / attestation_generate.network

- **Guard**: `IsNetworkStateNotRunning`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsNetworkStateNotRunning) present in teku but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsNetworkStateNotRunning' is PRESENT in all deviating clients (teku).

### FP-131: attestation_generate / attestation_generate.network

- **Guard**: `IsNilAttestationSourceEpochsBucket`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsNilAttestationSourceEpochsBucket) present in teku but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsNilAttestationSourceEpochsBucket' is PRESENT in all deviating clients (teku).

### FP-132: attestation_generate / attestation_generate.network

- **Guard**: `IsGossipStarted`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, network, IsGossipStarted) present in teku but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsGossipStarted' is PRESENT in all deviating clients (teku).

### FP-133: attestation_generate / attestation_generate.validation

- **Guard**: `IsBlockInBeaconDBForAttestation`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsBlockInBeaconDBForAttestation) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBlockInBeaconDBForAttestation' is PRESENT in all deviating clients (prysm).

### FP-134: attestation_generate / attestation_generate.validation

- **Guard**: `IsBlockRootNilForBootstrap`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsBlockRootNilForBootstrap) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBlockRootNilForBootstrap' is PRESENT in all deviating clients (prysm).

### FP-135: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationTargetEpochCurrentEpoch`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsAttestationTargetEpochCurrentEpoch) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationTargetEpochCurrentEpoch' is PRESENT in all deviating clients (prysm).

### FP-136: attestation_generate / attestation_generate.validation

- **Guard**: `IsCheckpointStatePresent`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsCheckpointStatePresent) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsCheckpointStatePresent' is PRESENT in all deviating clients (prysm).

### FP-137: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationBitfieldEmpty`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsAttestationBitfieldEmpty) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationBitfieldEmpty' is PRESENT in all deviating clients (prysm).

### FP-138: attestation_generate / attestation_generate.validation

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsProposerSignatureValid) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (prysm).

### FP-139: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationBitfieldEmpty`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsAttestationBitfieldEmpty) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationBitfieldEmpty' is PRESENT in all deviating clients (prysm).

### FP-140: attestation_generate / attestation_generate.validation

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsProposerSignatureValid) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (prysm).

### FP-141: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationBitfieldEmpty`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsAttestationBitfieldEmpty) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationBitfieldEmpty' is PRESENT in all deviating clients (prysm).

### FP-142: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttesterSlashingDoubleVote`
- **Original Severity**: CRITICAL
- **Description**: Transition (attestation_generate, validation, IsAttesterSlashingDoubleVote) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttesterSlashingDoubleVote' is PRESENT in all deviating clients (prysm).

### FP-143: attestation_generate / attestation_generate.validation

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsProposerSignatureValid) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (prysm).

### FP-144: attestation_generate / attestation_generate.validation

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsProposerSignatureValid) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (prysm).

### FP-145: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationWithinInclusionWindow`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsAttestationWithinInclusionWindow) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationWithinInclusionWindow' is PRESENT in all deviating clients (prysm).

### FP-146: attestation_generate / attestation_generate.validation

- **Guard**: `IsTimelyTargetPostDeneb`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsTimelyTargetPostDeneb) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsTimelyTargetPostDeneb' is PRESENT in all deviating clients (prysm).

### FP-147: attestation_generate / attestation_generate.validation

- **Guard**: `IsSlotWithinAttestationPropagationRange`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsSlotWithinAttestationPropagationRange) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsSlotWithinAttestationPropagationRange' is PRESENT in all deviating clients (prysm).

### FP-148: attestation_generate / attestation_generate.validation

- **Guard**: `IsPostElectraForkEpoch`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsPostElectraForkEpoch) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPostElectraForkEpoch' is PRESENT in all deviating clients (prysm).

### FP-149: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationBitfieldEmpty`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsAttestationBitfieldEmpty) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationBitfieldEmpty' is PRESENT in all deviating clients (prysm).

### FP-150: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationEpochOutOfRange`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsAttestationEpochOutOfRange) present in prysm but no equivalent in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationEpochOutOfRange' is PRESENT in all deviating clients (prysm).

### FP-151: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationEpochOutOfRange`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsAttestationEpochOutOfRange) present in prysm but no equivalent in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationEpochOutOfRange' is PRESENT in all deviating clients (prysm).

### FP-152: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttesterSlashingDoubleVote`
- **Original Severity**: CRITICAL
- **Description**: Transition (attestation_generate, validation, IsAttesterSlashingDoubleVote) present in prysm but no equivalent in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttesterSlashingDoubleVote' is PRESENT in all deviating clients (prysm).

### FP-153: attestation_generate / attestation_generate.validation

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsProposerSignatureValid) present in prysm but no equivalent in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (prysm).

### FP-154: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttesterSlashingDoubleVote`
- **Original Severity**: CRITICAL
- **Description**: Transition (attestation_generate, validation, IsAttesterSlashingDoubleVote) present in prysm but no equivalent in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttesterSlashingDoubleVote' is PRESENT in all deviating clients (prysm).

### FP-155: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationEpochOutOfRange`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsAttestationEpochOutOfRange) present in prysm but no equivalent in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationEpochOutOfRange' is PRESENT in all deviating clients (prysm).

### FP-156: attestation_generate / attestation_generate.validation

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsProposerSignatureValid) present in prysm but no equivalent in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (prysm).

### FP-157: attestation_generate / attestation_generate.validation

- **Guard**: `IsBlockInBeaconDBForAttestation`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsBlockInBeaconDBForAttestation) present in grandine but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBlockInBeaconDBForAttestation' is PRESENT in all deviating clients (teku).

### FP-158: attestation_generate / attestation_generate.validation

- **Guard**: `IsBlockRootNilForBootstrap`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsBlockRootNilForBootstrap) present in grandine but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBlockRootNilForBootstrap' is PRESENT in all deviating clients (teku).

### FP-159: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationTargetEpochCurrentEpoch`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsAttestationTargetEpochCurrentEpoch) present in grandine but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationTargetEpochCurrentEpoch' is PRESENT in all deviating clients (teku).

### FP-160: attestation_generate / attestation_generate.validation

- **Guard**: `IsCheckpointStatePresent`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsCheckpointStatePresent) present in grandine but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsCheckpointStatePresent' is PRESENT in all deviating clients (teku).

### FP-161: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationBitfieldEmpty`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsAttestationBitfieldEmpty) present in grandine but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationBitfieldEmpty' is PRESENT in all deviating clients (teku).

### FP-162: attestation_generate / attestation_generate.validation

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsProposerSignatureValid) present in grandine but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (teku).

### FP-163: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationBitfieldEmpty`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsAttestationBitfieldEmpty) present in grandine but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationBitfieldEmpty' is PRESENT in all deviating clients (teku).

### FP-164: attestation_generate / attestation_generate.validation

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsProposerSignatureValid) present in grandine but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (teku).

### FP-165: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationBitfieldEmpty`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsAttestationBitfieldEmpty) present in grandine but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationBitfieldEmpty' is PRESENT in all deviating clients (teku).

### FP-166: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttesterSlashingDoubleVote`
- **Original Severity**: CRITICAL
- **Description**: Transition (attestation_generate, validation, IsAttesterSlashingDoubleVote) present in grandine but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttesterSlashingDoubleVote' is PRESENT in all deviating clients (teku).

### FP-167: attestation_generate / attestation_generate.validation

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsProposerSignatureValid) present in grandine but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (teku).

### FP-168: attestation_generate / attestation_generate.validation

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsProposerSignatureValid) present in grandine but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (teku).

### FP-169: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationWithinInclusionWindow`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsAttestationWithinInclusionWindow) present in grandine but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationWithinInclusionWindow' is PRESENT in all deviating clients (teku).

### FP-170: attestation_generate / attestation_generate.validation

- **Guard**: `IsTimelyTargetPostDeneb`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsTimelyTargetPostDeneb) present in grandine but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsTimelyTargetPostDeneb' is PRESENT in all deviating clients (teku).

### FP-171: attestation_generate / attestation_generate.validation

- **Guard**: `IsSlotWithinAttestationPropagationRange`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsSlotWithinAttestationPropagationRange) present in grandine but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsSlotWithinAttestationPropagationRange' is PRESENT in all deviating clients (teku).

### FP-172: attestation_generate / attestation_generate.validation

- **Guard**: `IsPostElectraForkEpoch`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsPostElectraForkEpoch) present in grandine but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPostElectraForkEpoch' is PRESENT in all deviating clients (teku).

### FP-173: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationBitfieldEmpty`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsAttestationBitfieldEmpty) present in grandine but no equivalent in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationBitfieldEmpty' is PRESENT in all deviating clients (teku).

### FP-174: attestation_generate / attestation_generate.validation

- **Guard**: `IsSigningRecordOutdated`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsSigningRecordOutdated) present in teku but no equivalent in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsSigningRecordOutdated' is PRESENT in all deviating clients (teku).

### FP-175: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttesterSlashingDoubleVote`
- **Original Severity**: CRITICAL
- **Description**: Transition (attestation_generate, validation, IsAttesterSlashingDoubleVote) present in teku but no equivalent in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttesterSlashingDoubleVote' is PRESENT in all deviating clients (teku).

### FP-176: attestation_generate / attestation_generate.validation

- **Guard**: `IsValidatorUnslashedAndParticipating`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsValidatorUnslashedAndParticipating) present in teku but no equivalent in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorUnslashedAndParticipating' is PRESENT in all deviating clients (teku).

### FP-177: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationNotAggregated`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsAttestationNotAggregated) present in teku but no equivalent in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationNotAggregated' is PRESENT in all deviating clients (teku).

### FP-178: attestation_generate / attestation_generate.validation

- **Guard**: `IsAggregateAndProofSignatureInvalid`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsAggregateAndProofSignatureInvalid) present in teku but no equivalent in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAggregateAndProofSignatureInvalid' is PRESENT in all deviating clients (teku).

### FP-179: attestation_generate / attestation_generate.validation

- **Guard**: `IsAttestationAggregationBitsDisjoint`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, validation, IsAttestationAggregationBitsDisjoint) present in teku but no equivalent in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationAggregationBitsDisjoint' is PRESENT in all deviating clients (teku).

### FP-180: attestation_generate / attestation_generate.state

- **Guard**: `IsEpochNotAdvanced`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, state, IsEpochNotAdvanced) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsEpochNotAdvanced' is PRESENT in all deviating clients (prysm).

### FP-181: attestation_generate / attestation_generate.state

- **Guard**: `IsSlotAtGenesisSlot`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, state, IsSlotAtGenesisSlot) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsSlotAtGenesisSlot' is PRESENT in all deviating clients (prysm).

### FP-182: attestation_generate / attestation_generate.state

- **Guard**: `IsHeadBlockTimely`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, state, IsHeadBlockTimely) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsHeadBlockTimely' is PRESENT in all deviating clients (prysm).

### FP-183: attestation_generate / attestation_generate.state

- **Guard**: `IsHeadSlotLagBeyondSyncTolerance`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, state, IsHeadSlotLagBeyondSyncTolerance) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsHeadSlotLagBeyondSyncTolerance' is PRESENT in all deviating clients (prysm).

### FP-184: attestation_generate / attestation_generate.state

- **Guard**: `IsHeadBlockNotTimelyForReorg`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, state, IsHeadBlockNotTimelyForReorg) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsHeadBlockNotTimelyForReorg' is PRESENT in all deviating clients (prysm).

### FP-185: attestation_generate / attestation_generate.state

- **Guard**: `IsBlockInBeaconDBForAttestation`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, state, IsBlockInBeaconDBForAttestation) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBlockInBeaconDBForAttestation' is PRESENT in all deviating clients (prysm).

### FP-186: attestation_generate / attestation_generate.state

- **Guard**: `IsBlockRootNilForBootstrap`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, state, IsBlockRootNilForBootstrap) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBlockRootNilForBootstrap' is PRESENT in all deviating clients (prysm).

### FP-187: attestation_generate / attestation_generate.state

- **Guard**: `IsPostElectraForkEpoch`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, state, IsPostElectraForkEpoch) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPostElectraForkEpoch' is PRESENT in all deviating clients (prysm).

### FP-188: attestation_generate / attestation_generate.state

- **Guard**: `IsAttestationPhase0`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, state, IsAttestationPhase0) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationPhase0' is PRESENT in all deviating clients (prysm).

### FP-189: attestation_generate / attestation_generate.state

- **Guard**: `IsPostAltairState`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, state, IsPostAltairState) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPostAltairState' is PRESENT in all deviating clients (prysm).

### FP-190: attestation_generate / attestation_generate.state

- **Guard**: `IsAttestationTargetEpochCurrentEpoch`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, state, IsAttestationTargetEpochCurrentEpoch) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationTargetEpochCurrentEpoch' is PRESENT in all deviating clients (prysm).

### FP-191: attestation_generate / attestation_generate.state

- **Guard**: `IsCheckpointStatePresent`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, state, IsCheckpointStatePresent) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsCheckpointStatePresent' is PRESENT in all deviating clients (prysm).

### FP-192: attestation_generate / attestation_generate.state

- **Guard**: `IsStateRootMismatch`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, state, IsStateRootMismatch) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsStateRootMismatch' is PRESENT in all deviating clients (prysm).

### FP-193: attestation_generate / attestation_generate.state

- **Guard**: `IsAttestationEpochOutOfRange`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, state, IsAttestationEpochOutOfRange) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationEpochOutOfRange' is PRESENT in all deviating clients (prysm).

### FP-194: attestation_generate / attestation_generate.state

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, state, IsProposerSignatureValid) present in grandine but no equivalent in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (prysm).

### FP-195: attestation_generate / attestation_generate.state

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, state, IsProposerSignatureValid) present in prysm but no equivalent in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (prysm).

### FP-196: attestation_generate / attestation_generate.state

- **Guard**: `IsContextCancelled`
- **Original Severity**: MAJOR
- **Description**: Transition (attestation_generate, state, IsContextCancelled) present in prysm but no equivalent in grandine.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsContextCancelled' is PRESENT in all deviating clients (prysm).

### FP-197: attestation_generate / attestation_generate.state

- **Guard**: `IsEpochNotAdvanced`
- **Original Severity**: CRITICAL
- **Description**: State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsEpochNotAdvanced' is PRESENT in all deviating clients (teku).

### FP-198: attestation_generate / attestation_generate.state

- **Guard**: `IsSlotAtGenesisSlot`
- **Original Severity**: CRITICAL
- **Description**: State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsSlotAtGenesisSlot' is PRESENT in all deviating clients (teku).

### FP-199: attestation_generate / attestation_generate.state

- **Guard**: `IsHeadBlockTimely`
- **Original Severity**: CRITICAL
- **Description**: State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsHeadBlockTimely' is PRESENT in all deviating clients (teku).

### FP-200: attestation_generate / attestation_generate.state

- **Guard**: `IsHeadSlotLagBeyondSyncTolerance`
- **Original Severity**: CRITICAL
- **Description**: State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsHeadSlotLagBeyondSyncTolerance' is PRESENT in all deviating clients (teku).

### FP-201: attestation_generate / attestation_generate.state

- **Guard**: `IsHeadBlockNotTimelyForReorg`
- **Original Severity**: CRITICAL
- **Description**: State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsHeadBlockNotTimelyForReorg' is PRESENT in all deviating clients (teku).

### FP-202: attestation_generate / attestation_generate.state

- **Guard**: `IsBlockInBeaconDBForAttestation`
- **Original Severity**: CRITICAL
- **Description**: State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBlockInBeaconDBForAttestation' is PRESENT in all deviating clients (teku).

### FP-203: attestation_generate / attestation_generate.state

- **Guard**: `IsBlockRootNilForBootstrap`
- **Original Severity**: CRITICAL
- **Description**: State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBlockRootNilForBootstrap' is PRESENT in all deviating clients (teku).

### FP-204: attestation_generate / attestation_generate.state

- **Guard**: `IsPostElectraForkEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPostElectraForkEpoch' is PRESENT in all deviating clients (teku).

### FP-205: attestation_generate / attestation_generate.state

- **Guard**: `IsAttestationPhase0`
- **Original Severity**: CRITICAL
- **Description**: State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationPhase0' is PRESENT in all deviating clients (teku).

### FP-206: attestation_generate / attestation_generate.state

- **Guard**: `IsPostAltairState`
- **Original Severity**: CRITICAL
- **Description**: State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPostAltairState' is PRESENT in all deviating clients (teku).

### FP-207: attestation_generate / attestation_generate.state

- **Guard**: `IsAttestationTargetEpochCurrentEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationTargetEpochCurrentEpoch' is PRESENT in all deviating clients (teku).

### FP-208: attestation_generate / attestation_generate.state

- **Guard**: `IsCheckpointStatePresent`
- **Original Severity**: CRITICAL
- **Description**: State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsCheckpointStatePresent' is PRESENT in all deviating clients (teku).

### FP-209: attestation_generate / attestation_generate.state

- **Guard**: `IsStateRootMismatch`
- **Original Severity**: CRITICAL
- **Description**: State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsStateRootMismatch' is PRESENT in all deviating clients (teku).

### FP-210: attestation_generate / attestation_generate.state

- **Guard**: `IsAttestationEpochOutOfRange`
- **Original Severity**: CRITICAL
- **Description**: State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationEpochOutOfRange' is PRESENT in all deviating clients (teku).

### FP-211: attestation_generate / attestation_generate.state

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: CRITICAL
- **Description**: State category `state` in workflow `attestation_generate` exists in grandine, lodestar, prysm but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (teku).

### FP-212: attestation_generate / attestation_generate.initial

- **Guard**: `IsHeadSlotLagBeyondSyncTolerance`
- **Original Severity**: CRITICAL
- **Description**: State category `initial` in workflow `attestation_generate` exists in lighthouse but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsHeadSlotLagBeyondSyncTolerance' is PRESENT in all deviating clients (prysm).

### FP-213: attestation_generate / attestation_generate.initial

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `initial` in workflow `attestation_generate` exists in lighthouse but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorSubmissionMissingForEpoch' is PRESENT in all deviating clients (prysm).

### FP-214: attestation_generate / attestation_generate.initial

- **Guard**: `IsAttestationWithinInclusionWindow`
- **Original Severity**: CRITICAL
- **Description**: State category `initial` in workflow `attestation_generate` exists in lighthouse but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationWithinInclusionWindow' is PRESENT in all deviating clients (prysm).

### FP-215: attestation_generate / attestation_generate.initial

- **Guard**: `IsHeadSlotLagBeyondSyncTolerance`
- **Original Severity**: CRITICAL
- **Description**: State category `initial` in workflow `attestation_generate` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsHeadSlotLagBeyondSyncTolerance' is PRESENT in all deviating clients (teku).

### FP-216: attestation_generate / attestation_generate.initial

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `initial` in workflow `attestation_generate` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorSubmissionMissingForEpoch' is PRESENT in all deviating clients (teku).

### FP-217: attestation_generate / attestation_generate.initial

- **Guard**: `IsAttestationWithinInclusionWindow`
- **Original Severity**: CRITICAL
- **Description**: State category `initial` in workflow `attestation_generate` exists in lighthouse but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationWithinInclusionWindow' is PRESENT in all deviating clients (teku).

### FP-218: attestation_generate / attestation_generate.processing

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorSubmissionMissingForEpoch' is PRESENT in all deviating clients (prysm).

### FP-219: attestation_generate / attestation_generate.processing

- **Guard**: `IsCurrentSlotOrActiveValidatorsEmpty`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsCurrentSlotOrActiveValidatorsEmpty' is PRESENT in all deviating clients (prysm).

### FP-220: attestation_generate / attestation_generate.processing

- **Guard**: `IsSlotBeforeOffset`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsSlotBeforeOffset' is PRESENT in all deviating clients (prysm).

### FP-221: attestation_generate / attestation_generate.processing

- **Guard**: `IsAttestationPhase0`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationPhase0' is PRESENT in all deviating clients (prysm).

### FP-222: attestation_generate / attestation_generate.processing

- **Guard**: `IsPostAltairState`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPostAltairState' is PRESENT in all deviating clients (prysm).

### FP-223: attestation_generate / attestation_generate.processing

- **Guard**: `IsRequestRetryWithinMaxAttempts`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsRequestRetryWithinMaxAttempts' is PRESENT in all deviating clients (prysm).

### FP-224: attestation_generate / attestation_generate.processing

- **Guard**: `IsRetryAttemptsExhausted`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsRetryAttemptsExhausted' is PRESENT in all deviating clients (prysm).

### FP-225: attestation_generate / attestation_generate.processing

- **Guard**: `IsAttestationTargetEpochBeyondCurrentEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationTargetEpochBeyondCurrentEpoch' is PRESENT in all deviating clients (prysm).

### FP-226: attestation_generate / attestation_generate.processing

- **Guard**: `IsAttestationEpochOutOfRange`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationEpochOutOfRange' is PRESENT in all deviating clients (prysm).

### FP-227: attestation_generate / attestation_generate.processing

- **Guard**: `IsNilHeadBlock`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsNilHeadBlock' is PRESENT in all deviating clients (prysm).

### FP-228: attestation_generate / attestation_generate.processing

- **Guard**: `IsAttestationPhase0`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationPhase0' is PRESENT in all deviating clients (prysm).

### FP-229: attestation_generate / attestation_generate.processing

- **Guard**: `IsPostAltairState`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPostAltairState' is PRESENT in all deviating clients (prysm).

### FP-230: attestation_generate / attestation_generate.processing

- **Guard**: `IsPostElectraForkEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPostElectraForkEpoch' is PRESENT in all deviating clients (prysm).

### FP-231: attestation_generate / attestation_generate.processing

- **Guard**: `IsAttestationBitfieldEmpty`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationBitfieldEmpty' is PRESENT in all deviating clients (prysm).

### FP-232: attestation_generate / attestation_generate.processing

- **Guard**: `IsPostElectraForkEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPostElectraForkEpoch' is PRESENT in all deviating clients (prysm).

### FP-233: attestation_generate / attestation_generate.processing

- **Guard**: `IsAttestationPhase0`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationPhase0' is PRESENT in all deviating clients (prysm).

### FP-234: attestation_generate / attestation_generate.processing

- **Guard**: `IsPostAltairState`
- **Original Severity**: CRITICAL
- **Description**: State category `processing` in workflow `attestation_generate` exists in lighthouse, teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPostAltairState' is PRESENT in all deviating clients (prysm).

### FP-235: attestation_generate / attestation_generate.mode

- **Guard**: `IsCurrentSlotOrActiveValidatorsEmpty`
- **Original Severity**: CRITICAL
- **Description**: State category `mode` in workflow `attestation_generate` exists in grandine but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsCurrentSlotOrActiveValidatorsEmpty' is PRESENT in all deviating clients (prysm).

### FP-236: attestation_generate / attestation_generate.mode

- **Guard**: `IsAttestationDeadlineReached`
- **Original Severity**: CRITICAL
- **Description**: State category `mode` in workflow `attestation_generate` exists in grandine but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationDeadlineReached' is PRESENT in all deviating clients (prysm).

### FP-237: attestation_generate / attestation_generate.mode

- **Guard**: `IsTooLateForAttestationCreation`
- **Original Severity**: CRITICAL
- **Description**: State category `mode` in workflow `attestation_generate` exists in grandine but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsTooLateForAttestationCreation' is PRESENT in all deviating clients (prysm).

### FP-238: attestation_generate / attestation_generate.mode

- **Guard**: `IsGenesisTimeZero`
- **Original Severity**: CRITICAL
- **Description**: State category `mode` in workflow `attestation_generate` exists in grandine but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsGenesisTimeZero' is PRESENT in all deviating clients (prysm).

### FP-239: attestation_generate / attestation_generate.mode

- **Guard**: `IsAttestationSlotBeforeCurrentSlot`
- **Original Severity**: CRITICAL
- **Description**: State category `mode` in workflow `attestation_generate` exists in grandine but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationSlotBeforeCurrentSlot' is PRESENT in all deviating clients (prysm).

### FP-240: attestation_generate / attestation_generate.mode

- **Guard**: `IsCurrentSlotOrActiveValidatorsEmpty`
- **Original Severity**: CRITICAL
- **Description**: State category `mode` in workflow `attestation_generate` exists in grandine but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsCurrentSlotOrActiveValidatorsEmpty' is PRESENT in all deviating clients (teku).

### FP-241: attestation_generate / attestation_generate.mode

- **Guard**: `IsAttestationDeadlineReached`
- **Original Severity**: CRITICAL
- **Description**: State category `mode` in workflow `attestation_generate` exists in grandine but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationDeadlineReached' is PRESENT in all deviating clients (teku).

### FP-242: attestation_generate / attestation_generate.mode

- **Guard**: `IsTooLateForAttestationCreation`
- **Original Severity**: CRITICAL
- **Description**: State category `mode` in workflow `attestation_generate` exists in grandine but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsTooLateForAttestationCreation' is PRESENT in all deviating clients (teku).

### FP-243: attestation_generate / attestation_generate.mode

- **Guard**: `IsGenesisTimeZero`
- **Original Severity**: CRITICAL
- **Description**: State category `mode` in workflow `attestation_generate` exists in grandine but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsGenesisTimeZero' is PRESENT in all deviating clients (teku).

### FP-244: attestation_generate / attestation_generate.mode

- **Guard**: `IsAttestationSlotBeforeCurrentSlot`
- **Original Severity**: CRITICAL
- **Description**: State category `mode` in workflow `attestation_generate` exists in grandine but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationSlotBeforeCurrentSlot' is PRESENT in all deviating clients (teku).

### FP-245: attestation_generate / attestation_generate.block

- **Guard**: `IsBlockAlreadyAvailable`
- **Original Severity**: CRITICAL
- **Description**: State category `block` in workflow `attestation_generate` exists in grandine but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBlockAlreadyAvailable' is PRESENT in all deviating clients (prysm).

### FP-246: attestation_generate / attestation_generate.block

- **Guard**: `IsRangeRequestTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `block` in workflow `attestation_generate` exists in grandine but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsRangeRequestTimedOut' is PRESENT in all deviating clients (prysm).

### FP-247: attestation_generate / attestation_generate.block

- **Guard**: `IsPostElectraForkEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `block` in workflow `attestation_generate` exists in grandine but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPostElectraForkEpoch' is PRESENT in all deviating clients (prysm).

### FP-248: attestation_generate / attestation_generate.block

- **Guard**: `IsAttestationPhase0`
- **Original Severity**: CRITICAL
- **Description**: State category `block` in workflow `attestation_generate` exists in grandine but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationPhase0' is PRESENT in all deviating clients (prysm).

### FP-249: attestation_generate / attestation_generate.block

- **Guard**: `IsPostAltairState`
- **Original Severity**: CRITICAL
- **Description**: State category `block` in workflow `attestation_generate` exists in grandine but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPostAltairState' is PRESENT in all deviating clients (prysm).

### FP-250: attestation_generate / attestation_generate.block

- **Guard**: `IsBlockAlreadyAvailable`
- **Original Severity**: CRITICAL
- **Description**: State category `block` in workflow `attestation_generate` exists in grandine but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBlockAlreadyAvailable' is PRESENT in all deviating clients (teku).

### FP-251: attestation_generate / attestation_generate.block

- **Guard**: `IsRangeRequestTimedOut`
- **Original Severity**: CRITICAL
- **Description**: State category `block` in workflow `attestation_generate` exists in grandine but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsRangeRequestTimedOut' is PRESENT in all deviating clients (teku).

### FP-252: attestation_generate / attestation_generate.block

- **Guard**: `IsPostElectraForkEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `block` in workflow `attestation_generate` exists in grandine but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPostElectraForkEpoch' is PRESENT in all deviating clients (teku).

### FP-253: attestation_generate / attestation_generate.block

- **Guard**: `IsAttestationPhase0`
- **Original Severity**: CRITICAL
- **Description**: State category `block` in workflow `attestation_generate` exists in grandine but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationPhase0' is PRESENT in all deviating clients (teku).

### FP-254: attestation_generate / attestation_generate.block

- **Guard**: `IsPostAltairState`
- **Original Severity**: CRITICAL
- **Description**: State category `block` in workflow `attestation_generate` exists in grandine but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsPostAltairState' is PRESENT in all deviating clients (teku).

### FP-255: attestation_generate / attestation_generate.fork

- **Guard**: `IsBlockViable`
- **Original Severity**: CRITICAL
- **Description**: State category `fork` in workflow `attestation_generate` exists in grandine but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBlockViable' is PRESENT in all deviating clients (prysm).

### FP-256: attestation_generate / attestation_generate.fork

- **Guard**: `IsForkChoiceErrorMissingProtoArrayBlock`
- **Original Severity**: CRITICAL
- **Description**: State category `fork` in workflow `attestation_generate` exists in grandine but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsForkChoiceErrorMissingProtoArrayBlock' is PRESENT in all deviating clients (prysm).

### FP-257: attestation_generate / attestation_generate.fork

- **Guard**: `IsBlockViable`
- **Original Severity**: CRITICAL
- **Description**: State category `fork` in workflow `attestation_generate` exists in grandine but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsBlockViable' is PRESENT in all deviating clients (teku).

### FP-258: attestation_generate / attestation_generate.fork

- **Guard**: `IsForkChoiceErrorMissingProtoArrayBlock`
- **Original Severity**: CRITICAL
- **Description**: State category `fork` in workflow `attestation_generate` exists in grandine but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsForkChoiceErrorMissingProtoArrayBlock' is PRESENT in all deviating clients (teku).

### FP-259: attestation_generate / attestation_generate.start

- **Guard**: `IsRequestRetryWithinMaxAttempts`
- **Original Severity**: CRITICAL
- **Description**: State category `start` in workflow `attestation_generate` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsRequestRetryWithinMaxAttempts' is PRESENT in all deviating clients (prysm).

### FP-260: attestation_generate / attestation_generate.start

- **Guard**: `IsRetryAttemptsExhausted`
- **Original Severity**: CRITICAL
- **Description**: State category `start` in workflow `attestation_generate` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsRetryAttemptsExhausted' is PRESENT in all deviating clients (prysm).

### FP-261: attestation_generate / attestation_generate.start

- **Guard**: `IsOptimisticHead`
- **Original Severity**: CRITICAL
- **Description**: State category `start` in workflow `attestation_generate` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsOptimisticHead' is PRESENT in all deviating clients (prysm).

### FP-262: attestation_generate / attestation_generate.start

- **Guard**: `IsHeadSlotLagBeyondSyncTolerance`
- **Original Severity**: CRITICAL
- **Description**: State category `start` in workflow `attestation_generate` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsHeadSlotLagBeyondSyncTolerance' is PRESENT in all deviating clients (prysm).

### FP-263: attestation_generate / attestation_generate.start

- **Guard**: `IsRpcErrorSyncRequest`
- **Original Severity**: CRITICAL
- **Description**: State category `start` in workflow `attestation_generate` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsRpcErrorSyncRequest' is PRESENT in all deviating clients (prysm).

### FP-264: attestation_generate / attestation_generate.start

- **Guard**: `IsForwardSynced`
- **Original Severity**: CRITICAL
- **Description**: State category `start` in workflow `attestation_generate` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsForwardSynced' is PRESENT in all deviating clients (prysm).

### FP-265: attestation_generate / attestation_generate.start

- **Guard**: `IsValidatorNotYetActivated`
- **Original Severity**: CRITICAL
- **Description**: State category `start` in workflow `attestation_generate` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorNotYetActivated' is PRESENT in all deviating clients (prysm).

### FP-266: attestation_generate / attestation_generate.start

- **Guard**: `HasEmptyTodo`
- **Original Severity**: CRITICAL
- **Description**: State category `start` in workflow `attestation_generate` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'HasEmptyTodo' is PRESENT in all deviating clients (prysm).

### FP-267: attestation_generate / attestation_generate.waiting

- **Guard**: `IsTooLateForAttestationCreation`
- **Original Severity**: CRITICAL
- **Description**: State category `waiting` in workflow `attestation_generate` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsTooLateForAttestationCreation' is PRESENT in all deviating clients (prysm).

### FP-268: attestation_generate / attestation_generate.waiting

- **Guard**: `IsAttestationDeadlineReached`
- **Original Severity**: CRITICAL
- **Description**: State category `waiting` in workflow `attestation_generate` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationDeadlineReached' is PRESENT in all deviating clients (prysm).

### FP-269: attestation_generate / attestation_generate.waiting

- **Guard**: `IsTickStartOfSlot`
- **Original Severity**: CRITICAL
- **Description**: State category `waiting` in workflow `attestation_generate` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsTickStartOfSlot' is PRESENT in all deviating clients (prysm).

### FP-270: attestation_generate / attestation_generate.waiting

- **Guard**: `IsAttestationTimelyForPropagation`
- **Original Severity**: CRITICAL
- **Description**: State category `waiting` in workflow `attestation_generate` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationTimelyForPropagation' is PRESENT in all deviating clients (prysm).

### FP-271: attestation_generate / attestation_generate.signing

- **Guard**: `IsAttestationSignatureVerificationFailedForSlasher`
- **Original Severity**: CRITICAL
- **Description**: State category `signing` in workflow `attestation_generate` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationSignatureVerificationFailedForSlasher' is PRESENT in all deviating clients (prysm).

### FP-272: attestation_generate / attestation_generate.signing

- **Guard**: `IsContextCancelled`
- **Original Severity**: CRITICAL
- **Description**: State category `signing` in workflow `attestation_generate` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsContextCancelled' is PRESENT in all deviating clients (prysm).

### FP-273: attestation_generate / attestation_generate.signing

- **Guard**: `IsProposerSignatureValid`
- **Original Severity**: CRITICAL
- **Description**: State category `signing` in workflow `attestation_generate` exists in teku but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsProposerSignatureValid' is PRESENT in all deviating clients (prysm).

### FP-274: attestation_generate / attestation_generate.init

- **Guard**: `IsReorgDetected`
- **Original Severity**: CRITICAL
- **Description**: State category `init` in workflow `attestation_generate` exists in lodestar but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsReorgDetected' is PRESENT in all deviating clients (prysm).

### FP-275: attestation_generate / attestation_generate.init

- **Guard**: `IsAttestationDeadlineReached`
- **Original Severity**: CRITICAL
- **Description**: State category `init` in workflow `attestation_generate` exists in lodestar but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationDeadlineReached' is PRESENT in all deviating clients (prysm).

### FP-276: attestation_generate / attestation_generate.init

- **Guard**: `IsChainReorgEventReceiverPresent`
- **Original Severity**: CRITICAL
- **Description**: State category `init` in workflow `attestation_generate` exists in lodestar but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsChainReorgEventReceiverPresent' is PRESENT in all deviating clients (prysm).

### FP-277: attestation_generate / attestation_generate.init

- **Guard**: `IsReorgDetected`
- **Original Severity**: CRITICAL
- **Description**: State category `init` in workflow `attestation_generate` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsReorgDetected' is PRESENT in all deviating clients (teku).

### FP-278: attestation_generate / attestation_generate.init

- **Guard**: `IsAttestationDeadlineReached`
- **Original Severity**: CRITICAL
- **Description**: State category `init` in workflow `attestation_generate` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsAttestationDeadlineReached' is PRESENT in all deviating clients (teku).

### FP-279: attestation_generate / attestation_generate.init

- **Guard**: `IsChainReorgEventReceiverPresent`
- **Original Severity**: CRITICAL
- **Description**: State category `init` in workflow `attestation_generate` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsChainReorgEventReceiverPresent' is PRESENT in all deviating clients (teku).

### FP-280: attestation_generate / attestation_generate.error

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `attestation_generate` exists in lodestar but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorSubmissionMissingForEpoch' is PRESENT in all deviating clients (prysm).

### FP-281: attestation_generate / attestation_generate.error

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `attestation_generate` exists in lodestar but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorSubmissionMissingForEpoch' is PRESENT in all deviating clients (prysm).

### FP-282: attestation_generate / attestation_generate.error

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `attestation_generate` exists in lodestar but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorSubmissionMissingForEpoch' is PRESENT in all deviating clients (prysm).

### FP-283: attestation_generate / attestation_generate.error

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `attestation_generate` exists in lodestar but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorSubmissionMissingForEpoch' is PRESENT in all deviating clients (prysm).

### FP-284: attestation_generate / attestation_generate.error

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `attestation_generate` exists in lodestar but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorSubmissionMissingForEpoch' is PRESENT in all deviating clients (prysm).

### FP-285: attestation_generate / attestation_generate.error

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `attestation_generate` exists in lodestar but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorSubmissionMissingForEpoch' is PRESENT in all deviating clients (prysm).

### FP-286: attestation_generate / attestation_generate.error

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `attestation_generate` exists in lodestar but is missing in prysm.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorSubmissionMissingForEpoch' is PRESENT in all deviating clients (prysm).

### FP-287: attestation_generate / attestation_generate.error

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `attestation_generate` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorSubmissionMissingForEpoch' is PRESENT in all deviating clients (teku).

### FP-288: attestation_generate / attestation_generate.error

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `attestation_generate` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorSubmissionMissingForEpoch' is PRESENT in all deviating clients (teku).

### FP-289: attestation_generate / attestation_generate.error

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `attestation_generate` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorSubmissionMissingForEpoch' is PRESENT in all deviating clients (teku).

### FP-290: attestation_generate / attestation_generate.error

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `attestation_generate` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorSubmissionMissingForEpoch' is PRESENT in all deviating clients (teku).

### FP-291: attestation_generate / attestation_generate.error

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `attestation_generate` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorSubmissionMissingForEpoch' is PRESENT in all deviating clients (teku).

### FP-292: attestation_generate / attestation_generate.error

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `attestation_generate` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorSubmissionMissingForEpoch' is PRESENT in all deviating clients (teku).

### FP-293: attestation_generate / attestation_generate.error

- **Guard**: `IsValidatorSubmissionMissingForEpoch`
- **Original Severity**: CRITICAL
- **Description**: State category `error` in workflow `attestation_generate` exists in lodestar but is missing in teku.
- **Rejection Reason**: Code evidence shows the feature described by guard 'IsValidatorSubmissionMissingForEpoch' is PRESENT in all deviating clients (teku).
