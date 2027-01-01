# Signature Verification Demo

This demo shows which signatures gittuf checks when it verifies a change, and
which ones it ignores. It adds branch and file rules, signs commits, RSL
entries, and approvals, and shows the verification result for each case. See
[gittuf/demo#84](https://github.com/gittuf/demo/issues/84).

The demo has 3 scenarios. Each scenario creates its own repository.

## Run Demo

You need `git`, `gittuf`, and `ssh-keygen`.

To run the demo with commentary:

```bash
python3 run-signatures-demo.py
```

To run it without pausing between steps:

```bash
python3 run-signatures-demo.py --no-prompt
```


## Manual
 
If you prefer to run the demo manually, run the commands below in order. The setup step creates the signing keys, and each scenario creates its own repository next to them.
 
### Setup
 
```bash
# Temporary playground
export DEMO_DIR=$(mktemp -d)
cd $DEMO_DIR
export PAGER=cat
 
# Generate SSH signing keys (Mallory is never trusted)
mkdir keys
ssh-keygen -q -t ecdsa -N '' -C root -f keys/root
ssh-keygen -q -t ecdsa -N '' -C policy -f keys/policy
ssh-keygen -q -t ecdsa -N '' -C alice -f keys/alice
ssh-keygen -q -t ecdsa -N '' -C bob -f keys/bob
ssh-keygen -q -t ecdsa -N '' -C carol -f keys/carol
ssh-keygen -q -t ecdsa -N '' -C dave -f keys/dave
ssh-keygen -q -t ecdsa -N '' -C mallory -f keys/mallory
```
 
### Scenario 1: Branch rules
 
```bash
# Create repository: root of trust, policy, Alice, no rules
cd $DEMO_DIR
mkdir s01-branch-rules && cd s01-branch-rules
git init -b main
git config --local gpg.format ssh
git config --local commit.gpgsign true
git config --local user.signingkey ../keys/alice
git config --local user.name gittuf-demo
git config --local user.email gittuf.demo@example.com
gittuf trust init -k ../keys/root
gittuf trust add-policy-key -k ../keys/root --policy-key ../keys/policy.pub
gittuf policy init -k ../keys/policy
gittuf policy add-person -k ../keys/policy --person-ID alice --public-key ../keys/alice.pub
gittuf policy stage --local-only
gittuf policy apply --local-only
gittuf policy list-principals
 
# Add rule: main needs 1 signature from Alice
gittuf policy add-rule -k ../keys/policy --rule-name protect-main --rule-pattern git:refs/heads/main --authorize alice --threshold 1
gittuf policy stage --local-only
gittuf policy apply --local-only
gittuf policy list-rules
 
# Alice signs the commit and the RSL entry
echo 'Change by Alice' >> README.md
git add README.md
git commit -m 'Update README (Alice)'
gittuf rsl record main --local-only
git cat-file -p refs/gittuf/reference-state-log
 
# Succeeds: Alice signed the RSL entry
gittuf verify-ref main
 
# Mallory signs the commit, Alice signs the RSL entry
git config --local user.signingkey ../keys/mallory
echo 'Change by Mallory' >> README.md
git add README.md
git commit -m 'Update README (Mallory)'
git config --local user.signingkey ../keys/alice
gittuf rsl record main --local-only
 
# Succeeds: no file rule exists, so the commit signature is not checked
gittuf verify-ref main
 
# Unsigned commit, Alice signs the RSL entry
echo 'Unsigned change' >> README.md
git add README.md
git -c commit.gpgsign=false commit -m 'Unsigned update'
git cat-file -p HEAD
gittuf rsl record main --local-only
 
# Succeeds: no file rule exists, so an unsigned commit is allowed
gittuf verify-ref main
 
# Alice signs the commit, Mallory signs the RSL entry
echo 'Another change by Alice' >> README.md
git add README.md
git commit -m 'Update README (Alice again)'
git config --local user.signingkey ../keys/mallory
gittuf rsl record main --local-only
 
# Fails: Mallory is not authorized to sign RSL entries for main
gittuf verify-ref main
```
 
### Scenario 2: File rules
 
```bash
# Create repository: root of trust, policy, Alice, Bob, Carol, no rules
cd $DEMO_DIR
mkdir s02-file-rules && cd s02-file-rules
git init -b main
git config --local gpg.format ssh
git config --local commit.gpgsign true
git config --local user.signingkey ../keys/alice
git config --local user.name gittuf-demo
git config --local user.email gittuf.demo@example.com
gittuf trust init -k ../keys/root
gittuf trust add-policy-key -k ../keys/root --policy-key ../keys/policy.pub
gittuf policy init -k ../keys/policy
gittuf policy add-person -k ../keys/policy --person-ID alice --public-key ../keys/alice.pub
gittuf policy add-person -k ../keys/policy --person-ID bob --public-key ../keys/bob.pub
gittuf policy add-person -k ../keys/policy --person-ID carol --public-key ../keys/carol.pub
gittuf policy stage --local-only
gittuf policy apply --local-only
gittuf policy list-principals
 
# Add rules: main needs 1 of {Alice, Bob, Carol}; .github/* needs Carol; docs/* needs Alice or Bob
gittuf policy add-rule -k ../keys/policy --rule-name protect-main --rule-pattern git:refs/heads/main --authorize alice --authorize bob --authorize carol --threshold 1
gittuf policy add-rule -k ../keys/policy --rule-name protect-ci --rule-pattern 'file:.github/*' --authorize carol --threshold 1
gittuf policy add-rule -k ../keys/policy --rule-name protect-docs --rule-pattern 'file:docs/*' --authorize alice --authorize bob --threshold 1
gittuf policy stage --local-only
gittuf policy apply --local-only
gittuf policy list-rules
 
# Bob changes docs/ and signs the commit and the RSL entry
git config --local user.signingkey ../keys/bob
mkdir -p docs && echo 'Guide by Bob' >> docs/guide.md
git add docs/guide.md
git commit -m 'Add guide (Bob)'
gittuf rsl record main --local-only
 
# Succeeds: Bob is trusted for main and for docs/*
gittuf verify-ref main
 
# Mallory changes README.md (no file rule), Bob signs the RSL entry
git config --local user.signingkey ../keys/mallory
echo 'Typo fix by Mallory' >> README.md
git add README.md
git commit -m 'Fix typo (Mallory)'
git config --local user.signingkey ../keys/bob
gittuf rsl record main --local-only
 
# Succeeds: README.md is not protected by any file rule
gittuf verify-ref main
 
# Unsigned commit to docs/, Bob signs the RSL entry
echo 'Unsigned docs change' >> docs/guide.md
git add docs/guide.md
git -c commit.gpgsign=false commit -m 'Unsigned docs change'
gittuf rsl record main --local-only
 
# Fails: docs/* needs a commit signed by Alice or Bob
gittuf verify-ref main
 
# Rewind to last good state
git reset --hard HEAD~1
git update-ref refs/gittuf/reference-state-log refs/gittuf/reference-state-log~1
 
# Bob changes .github/, Carol signs the RSL entry
mkdir -p .github/workflows && echo 'steps: []' >> .github/workflows/ci.yml
git add .github/workflows/ci.yml
git commit -m 'Edit CI (Bob)'
git config --local user.signingkey ../keys/carol
gittuf rsl record main --local-only
 
# Fails: the .github/ commit is Bob's, and only Carol is trusted there
gittuf verify-ref main
 
# Rewind to last good state
git reset --hard HEAD~1
git update-ref refs/gittuf/reference-state-log refs/gittuf/reference-state-log~1
 
# Carol commits to .github/, Bob commits to docs/, Bob records both in one RSL entry
mkdir -p .github/workflows && echo 'steps: [test]' >> .github/workflows/ci.yml
git add .github/workflows/ci.yml
git commit -m 'Edit CI (Carol)'
git config --local user.signingkey ../keys/bob
echo 'More docs by Bob' >> docs/guide.md
git add docs/guide.md
git commit -m 'Extend guide (Bob)'
gittuf rsl record main --local-only
 
# Succeeds: each commit is checked only for the paths it changes
gittuf verify-ref main
 
# Carol changes .github/ and docs/ in one commit and signs the RSL entry
git config --local user.signingkey ../keys/carol
echo 'steps: [test, lint]' >> .github/workflows/ci.yml
echo 'CI notes by Carol' >> docs/guide.md
git add .github/workflows/ci.yml docs/guide.md
git commit -m 'Edit CI and docs (Carol)'
gittuf rsl record main --local-only
 
# Fails: Carol is not trusted for docs/*
gittuf verify-ref main
```
 
### Scenario 3: Approvals
 
```bash
# Create repository: root of trust, policy, Alice, Bob, Carol, Dave, no rules
cd $DEMO_DIR
mkdir s03-two-of-three && cd s03-two-of-three
git init -b main
git config --local gpg.format ssh
git config --local commit.gpgsign true
git config --local user.signingkey ../keys/alice
git config --local user.name gittuf-demo
git config --local user.email gittuf.demo@example.com
gittuf trust init -k ../keys/root
gittuf trust add-policy-key -k ../keys/root --policy-key ../keys/policy.pub
gittuf policy init -k ../keys/policy
gittuf policy add-person -k ../keys/policy --person-ID alice --public-key ../keys/alice.pub
gittuf policy add-person -k ../keys/policy --person-ID bob --public-key ../keys/bob.pub
gittuf policy add-person -k ../keys/policy --person-ID carol --public-key ../keys/carol.pub
gittuf policy add-person -k ../keys/policy --person-ID dave --public-key ../keys/dave.pub
gittuf policy stage --local-only
gittuf policy apply --local-only
gittuf policy list-principals
 
# Initial commit on main, recorded before any rule exists
echo 'Hello, world!' > README.md
git add README.md
git commit -m 'Initial commit'
gittuf rsl record main --local-only
 
# Add rule: main needs 2 of {Alice, Bob, Carol}
gittuf policy add-rule -k ../keys/policy --rule-name protect-main --rule-pattern git:refs/heads/main --authorize alice --authorize bob --authorize carol --threshold 2
gittuf policy stage --local-only
gittuf policy apply --local-only
gittuf policy list-rules
 
# Alice updates main on her own
echo 'Direct change by Alice' >> README.md
git add README.md
git commit -m 'Direct change (Alice)'
gittuf rsl record main --local-only
 
# Fails: one RSL signature is 1 of 2
gittuf verify-ref main
 
# Rewind to last good state
git reset --hard HEAD~1
git update-ref refs/gittuf/reference-state-log refs/gittuf/reference-state-log~1
 
# Alice makes the change on a feature branch
git checkout -b feature
echo 'Feature by Alice' >> feature.txt
git add feature.txt
git commit -m 'Add feature (Alice)'
gittuf rsl record feature --local-only
 
# Fails: no approvals yet
gittuf verify-mergeable --base-branch main --feature-branch feature
 
# Dave approves the merge
gittuf attest authorize -k ../keys/dave --from-ref feature main
gittuf attest apply --local-only
git grep -o '"keyid":"[^"]*"' refs/gittuf/attestations
 
# Still fails: Dave is not a principal of protect-main
gittuf verify-mergeable --base-branch main --feature-branch feature
 
# Bob approves the merge, then issues a duplicate approval
gittuf attest authorize -k ../keys/bob --from-ref feature main
gittuf attest apply --local-only
gittuf attest authorize -k ../keys/bob --from-ref feature main
gittuf attest apply --local-only
git grep -o '"keyid":"[^"]*"' refs/gittuf/attestations
 
# Succeeds: Bob's approval is 1 of 2 and the merger supplies the other.
# Bob's second signature replaced his first one.
gittuf verify-mergeable --base-branch main --feature-branch feature
 
# Alice adds a commit to feature after Bob approved
echo 'Follow-up by Alice' >> feature.txt
git add feature.txt
git commit -m 'Follow-up change (Alice)'
gittuf rsl record feature --local-only
 
# Fails: Bob approved a different merge tree, so his approval is stale
gittuf verify-mergeable --base-branch main --feature-branch feature
 
# Bob approves the new state
gittuf attest authorize -k ../keys/bob --from-ref feature main
gittuf attest apply --local-only
git grep -o '"keyid":"[^"]*"' refs/gittuf/attestations
 
# Succeeds: a new approval is issued for the updated merge tree
gittuf verify-mergeable --base-branch main --feature-branch feature
 
# Bob, who already approved, merges and signs the RSL entry
git checkout main
git merge --ff-only feature
git config --local user.signingkey ../keys/bob
gittuf rsl record main --local-only
 
# Fails: Bob signed twice but is one principal, 1 of 2
gittuf verify-ref main
 
# Rewind to last good state
git reset --hard HEAD~2
git update-ref refs/gittuf/reference-state-log refs/gittuf/reference-state-log~1
 
# Alice merges the change Bob approved
git merge --ff-only feature
git config --local user.signingkey ../keys/alice
gittuf rsl record main --local-only
 
# Succeeds: Alice (RSL entry) + Bob (approval attestation) = 2 of 2
gittuf verify-ref main
```
 

## What gittuf Checks

For which signatures gittuf checks for each type of rule, see the
[gittuf documentation](https://gittuf.dev/documentation/consumers/verifying).

## Scenarios

| # | Topic | Scenario demonstrated |
|---|---|---|
| 1 | Branch rules | A branch rule checks who signed the RSL entry. A commit signed by Mallory, or not signed at all, passes. An RSL entry signed by Mallory fails. |
| 2 | File rules | A file rule checks the signature of each commit, only for the paths it changes. A path with no file rule accepts any commit. A commit that changes two protected paths needs a signer trusted for both. |
| 3 | Approvals | With 2 of 3 required, one signature is not enough. An approval from someone outside the rule does not count, and signing the same approval twice counts once. An approval goes stale when the feature branch changes. A person who approves and also signs the RSL entry counts once. |

