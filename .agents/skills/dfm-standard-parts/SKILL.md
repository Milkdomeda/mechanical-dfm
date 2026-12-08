---
name: dfm-standard-parts
description: Select, source, place and verify standard and catalog components for mechanical assemblies and systems. Use before designing interfaces that mate with purchased fasteners, bearings, motors, belts, couplings or other standard parts, and when replacing their CAD or checking source traceability.
---

# Standard Parts

Use the published CAD geometry of the selected standard component as the basis for its mating interfaces. Apply this workflow to each standard or purchased component type in the assembly, then reuse the verified geometry for all matching occurrences.

## Select and source before designing the interface

1. Identify the manufacturer and ordering code, or the exact standard, size, length, grade and configuration. Record functional dimensions and required variants such as thread pitch, drive and head style, bearing seal, shaft flat, mounting pitch, and retention geometry. Select a supplier or a compliant standard variant when the brief delegates that decision.
2. Search the manufacturer or its authorized CAD configurator first. For commodity parts, use a supplier or established engineering catalog that identifies the exact standard and dimensional variant. Obtain a directly supplied or catalog-configured CAD file. Check the file's part identity and units against the published drawing. A similar part, different variant, or file with unconfirmed dimensions cannot stand in for the selected CAD.
3. Import the verified file. Preserve the catalog geometry, including bores, seating faces, shoulders, lead-ins, flats, sockets and other modeled profiles. Preserve supplier simplifications as supplied and record any consequential omission. Apply rigid placement, document internals represented by the file, and reuse the same source file for repeated occurrences. Use a neutral solid file such as STEP when possible.
4. Create a dimension-based form factor only when an exact usable CAD file cannot be found or obtained after checking the appropriate sources. Record the search and the distinction between no listing and an unavailable download. Use the selected supplier's drawing or a clearly identified standard for every relevant interface and clearance dimension. Record approximations and unsupported details. If a critical dimension is unavailable, keep that interface provisional. For a custom-length purchased item such as an endless belt, record which dimensions come from the supplier and which come from the assembly configuration.

## Place and verify the assembly

- Keep purchased parts as labeled assembly occurrences, with the selected catalog ID or standard variant recorded in the BOM. Where a supplier provides a multi-solid asset, keep its functional group together and preserve relevant subparts. Keep imported solids available for repeatable builds and record the source URL and file checksum. Follow the source's applicable terms when packaging or sharing files.
- Locate and orient each part using its functional datums. Use the real head, shank, seat, pilot, shaft, ring, flats and socket envelopes when checking placement, tolerance, tooling, or motion. Revise custom mating parts through the relevant manufacturing specialist if the catalog geometry conflicts. Confirm any intentional nominal fit by the specific faces, tolerances and loading assumptions.
- Check the delivered assembly and its BOM against the source record. Report the coverage of verified catalog CAD and the documented fallbacks. Keep physical fit, capability, and vendor CAD simplifications visible at handoff. Use [source and verification evidence](references/source-and-verification.md) as the record.
