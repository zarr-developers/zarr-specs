.. _zeps:

=================================
Zarr Enhancement Proposals (ZEPs)
=================================

A ZEP (Zarr Enhancement Proposal) is a design document that records a larger,
impactful change to the Zarr specification: the problem it solves, the proposed
design, its impact on users and implementations, the alternatives that were
considered, and the decision that was taken.

Specification ZEPs are published here, together with the specification. ZEP 0,
which defines the ZEP process, and the other process and informational ZEPs are
published on the `Process ZEPs <https://zarr.dev/zeps>`_ site and are linked
below.

.. list-table::
   :header-rows: 1
   :widths: 10 60 15 15

   * - ZEP
     - Title
     - Status
     - Type
   * - `0 <https://zarr.dev/zeps/active/ZEP0000.html>`__
     - `Purpose and process <https://zarr.dev/zeps/active/ZEP0000.html>`__
     - Active
     - Process
   * - :doc:`1 <zep0001>`
     - :doc:`Zarr specification version 3 <zep0001>`
     - Accepted
     - Specification
   * - :doc:`2 <zep0002>`
     - :doc:`Sharding codec <zep0002>`
     - Accepted
     - Specification
   * - `11 <https://zarr.dev/zeps/active/ZEP0011.html>`__
     - `Updates to Zarr Project Governance <https://zarr.dev/zeps/active/ZEP0011.html>`__
     - Active
     - Process

.. _zeps-process:

Proposing a specification ZEP
=============================

A specification ZEP is proposed in a **single pull request** to the
`zarr-specs <https://github.com/zarr-developers/zarr-specs>`_ repository. The
pull request contains both the ZEP document and the changes to the specification
that the ZEP proposes, so that the change and the record of the decision are
reviewed and merged together.

Small, uncontroversial changes to the specification (clarifications, fixes,
editorial changes) do not need a ZEP and can be proposed as a regular pull
request.

1. **Gauge interest.** Before writing a ZEP, discuss the idea with the community,
   e.g. in an issue in this repository, on `Zulip <https://ossci.zulipchat.com/>`_
   or in a Zarr community meeting.

2. **Claim a number.** ZEP numbers are shared between this repository and the
   `ZEPs repository <https://github.com/zarr-developers/zeps>`_. Use the next number
   that is not used by a published ZEP or an open pull request in either
   repository.

3. **Write the ZEP.** Copy the :doc:`template <template>` to
   ``docs/zeps/zepNNNN.md``, fill in all sections, and add the ZEP to the table
   and the table of contents on this page with status *Draft*.

4. **Change the specification.** Make the specification changes the ZEP proposes
   in the same pull request, including a change log entry where applicable.

5. **Discuss.** The pull request is the canonical place for discussion. Link it
   in the ``Discussion`` header of the ZEP. Implementations prototyping the change
   should be linked from the *Implementation* section.

6. **Decide.** Specification ZEPs are decided by the
   `Zarr Format Working Group (ZFWG)
   <https://github.com/zarr-developers/governance/tree/main/affiliated-projects/zarr-format-working-group>`_,
   following the *Specification Decisions* procedure in its charter: Members
   approve or object on the pull request, and it is merged once the approval
   criteria there are met. The change becomes part of a published version of the
   specification with the next specification release.

   - If the ZEP is **accepted**, set its status to *Accepted*, add a
     ``Resolution`` header linking to the decision, and merge the pull request.
   - If the ZEP is **rejected** or **withdrawn**, remove the specification
     changes from the pull request, set the status accordingly, add a
     ``Resolution`` header, and merge the ZEP document on its own, so that the
     decision and its rationale stay on record.

ZEPs are not edited after acceptance except for editorial fixes and status
changes (e.g. *Superseded*). Later changes to the same part of the
specification are made by a new ZEP or a regular pull request, as appropriate.

.. toctree::
   :hidden:
   :maxdepth: 1

   zep0001
   zep0002
   template
