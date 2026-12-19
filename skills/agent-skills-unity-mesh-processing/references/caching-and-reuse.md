# Caching, hinting, and data reuse

## Problem

Mesh operators are expensive and are re-run constantly: every preview
refresh, every settings change, every build, often over the same body
and several garments. Recomputing from scratch each time makes
preview unusable and builds slow; caching with an incomplete key
makes preview lie. The feature is reusing every intermediate that is
still valid, with keys that state exactly what each result read.

## Method

- **Content-hash result cache.** Key the result by a hash of
  everything the computation reads: positions, normals, tangents,
  UVs, bone weights, every BlendShape's deltas, the settings, and the
  correspondence inputs. A channel left out of the key is a stale
  result waiting for that channel to change. Hash incrementally —
  per-shape and per-channel sub-hashes combined — so an unchanged
  shape is not rehashed when another changes.
- **Cache the source-side structures.** The body-side BVH, signed
  distance field, winding cluster tree, and correspondence are built
  once per body state and shared by every garment and every operator
  against that body. Their key is the body content hash, not the
  garment's.
- **Hinting.** A closest-point query that starts from the previous
  answer's triangle — the same vertex last iteration, a neighbouring
  vertex, the correspondence already computed — prunes almost
  everything. Pass the hint triangle into the BVH query as the
  initial best; the answer stays exact, the traversal shrinks.
- **Warm start.** Iterative solves (inpainting, smoothing with
  re-projection, fitting) start from the previous result when the
  inputs changed slightly, and from the correspondence field when
  they changed entirely. Convergence tolerance, not iteration count,
  decides when to stop, so a warm start changes cost, not results.
- **Skip what is provably unchanged.** Face samples whose triangle
  cannot reach the surface, garments whose inputs hash identically,
  smoothing ranges outside the affected region: each skip is a stated
  geometric or hash condition, never a heuristic that can skip real
  work. Range-limited smoothing precomputes its weights once per
  range, not per pass.
- **Measure both sides.** Report cold time, warm time, and cache-hit
  time separately. A cache whose hit path is not measured is assumed
  broken.

## Sample code

```csharp
// Result cache: the key is everything the computation read.
ulong key = Combine(
    HashPositions(body), HashNormals(body), HashTangents(body),
    HashUvs(body), HashBoneWeights(body),
    HashBlendShapeDeltas(body),          // per-shape sub-hashes, combined
    HashPositions(garment), HashSettings(settings));
if (resultCache.TryGetValue(key, out var cached)) return cached;

// Hinted closest point: exact answer, pruned traversal.
var hit = bodyBvh.ClosestPoint(p, hintTriangle: previousTriangle[i],
                               out var bary, out int tri);
previousTriangle[i] = tri;
```

## Merits

- Preview and build share one computation and one cache, so preview
  drift is a key bug with a definite location.
- Hinting and warm starts cut the repeated-query cost that dominates
  iterative solves, without approximation.
- Source-side structures amortize across garments, which is where
  multi-garment avatars spend their time.

## Demerits

- Hashing is itself O(vertices × channels); incremental sub-hashes
  and hashing only what the operator reads keep it below the saved
  work, but a trivial operator can cost more to key than to run.
- Cached results hold memory per distinct input; the cache needs a
  stated bound and eviction, or a long editing session grows without
  limit.
- A warm start couples results to history at loose tolerances; the
  tolerance must be tight enough that cold and warm agree within the
  feature's stated precision.

## NEVER

- Never key a cache on object identity, name, or a subset of the
  channels the computation reads.
- Never let a hint change the answer; a hint prunes traversal, it
  does not select the result.
- Never skip work on a heuristic condition; skips are geometric or
  hash proofs.
- Never hold caches in statics that survive across builds without a
  content key; state lives in the build context or behind the hash.
- Never ship a cache whose hit path has not been measured.
