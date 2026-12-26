# Specification ZEPs

A ZEP (Zarr Enhancement Proposal) is a design document that records a larger,
impactful change to the Zarr specification: the problem it solves, the proposed
design, its impact on users and implementations, the alternatives that were
considered, and the decision that was taken.

The specification ZEPs live in this folder, next to the specification they
change. They are published on the ZEPs website at <https://zarr.dev/zeps/>,
together with the process ZEPs from the
[ZEPs repository](https://github.com/zarr-developers/zeps). The website is
rebuilt whenever a ZEP in this folder changes on `main`.

## Proposing a specification ZEP

A specification ZEP is proposed in a **single pull request** to this repository.
The pull request contains both the ZEP document and the changes to the
specification that the ZEP proposes, so that the change and the record of the
decision are reviewed and merged together.

Small, uncontroversial changes to the specification (clarifications, fixes,
editorial changes) do not need a ZEP and can be proposed as a regular pull
request.

1. **Gauge interest.** Before writing a ZEP, discuss the idea with the community,
   e.g. in an issue in this repository, on [Zulip](https://ossci.zulipchat.com/)
   or in a Zarr community meeting.

2. **Claim a number.** ZEP numbers are shared between this repository and the
   [ZEPs repository](https://github.com/zarr-developers/zeps). Use the next
   number that is not used by a published ZEP or an open pull request in either
   repository.

3. **Write the ZEP.** Copy the [template](template.md) to `zeps/ZEPNNNN.md`,
   where `NNNN` is the four-digit ZEP number, fill in all sections, and set the
   status to *Draft*. The ZEP's `Status` header decides where it is listed on the
   ZEPs website.

4. **Change the specification.** Make the specification changes the ZEP proposes
   in the same pull request, including a change log entry where applicable.

5. **Discuss.** The pull request is the canonical place for discussion. Link it
   in the `Discussion` header of the ZEP. Implementations prototyping the change
   should be linked from the *Implementation* section.

6. **Decide.** Specification ZEPs are decided by the
   [Zarr Format Working Group (ZFWG)](https://github.com/zarr-developers/governance/tree/main/affiliated-projects/zarr-format-working-group),
   following the *Specification Decisions* procedure in its charter: Members
   approve or object on the pull request, and it is merged once the approval
   criteria there are met. The change becomes part of a published version of the
   specification with the next specification release.

   - If the ZEP is **accepted**, set its status to *Accepted*, add a
     `Resolution` header linking to the decision, and merge the pull request.
   - If the ZEP is **rejected** or **withdrawn**, remove the specification
     changes from the pull request, set the status accordingly, add a
     `Resolution` header, and merge the ZEP document on its own, so that the
     decision and its rationale stay on record.

ZEPs are not edited after acceptance except for editorial fixes and status
changes (e.g. *Superseded*). Later changes to the same part of the
specification are made by a new ZEP or a regular pull request, as appropriate.

## Format

ZEPs are Markdown files that render both on GitHub and on the ZEPs website
([VitePress](https://vitepress.dev/)). Keep to plain Markdown:

- Start with YAML front matter that has a one-sentence `description`.
- Link to specification pages with absolute URLs
  (`https://zarr-specs.readthedocs.io/en/latest/...`).
- Images can be referenced with a path relative to the ZEP, e.g.
  `../docs/v3/codecs/sharding-indexed/sharding.png`.
