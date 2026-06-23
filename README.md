# Contribution 1663: feat: Add built-in paginator classes for date and datetime ranges

**Contribution Number:** 1  
**Student:** Audrey Dang  
**Issue:** [Add built-in paginator classes for date and datetime ranges](https://github.com/meltano/sdk/issues/1663)  
**Status:** Phase III - Completed

---

## Why I Chose This Issue

This issue interests me because it addresses a common challenge in data engineering and API integrations: handling APIs that impose limits on date or datetime query ranges. In several of my projects, I have worked with data ingestion pipelines that required iterative fetching across time windows, including managing datetime boundaries, incremental loads, and ensuring complete data retrieval without duplication. Building a reusable `BaseAPIPaginator` for date-based pagination aligns well with my experience designing maintainable Python components and creating abstractions that simplify repetitive integration logic.

I’m also interested in contributing because it provides an opportunity to work on a feature that can benefit a broad range of users and connectors. The problem involves both API design and practical data processing considerations, which are areas I enjoy working in. Through this contribution, I hope to deepen my understanding of the project's architecture, learn more about its pagination framework and testing practices, and gain experience implementing a generalized solution that is flexible enough to support different API behaviors while remaining easy for developers to adopt.

---

## Understanding the Issue

### Problem Description

Singer SDK currently provides several reusable pagination strategies (token-based, offset-based, header-based, and HATEOAS), but it lacks support for APIs that paginate data by date or datetime ranges.

Many APIs restrict requests to a maximum time window (for example, 30 days of data per request). To work around these limits, tap authors must manually implement logic to split a larger date range into smaller chunks, advance through each window, and handle edge cases such as partial final windows and timezone-aware datetimes.

This functionality is common across many taps, yet there is no built-in paginator to support it. As a result, date-range pagination logic is duplicated across projects, increasing maintenance burden and the risk of inconsistent behavior. A reusable `DateRangePaginator` (and optionally `DatetimeRangePaginator`) would provide a standardized way to iterate through fixed date windows while integrating with the existing pagination framework.

### Expected Behavior

Singer SDK should provide a reusable paginator for APIs that require data to be retrieved in fixed date or datetime windows.

A tap author should be able to configure a paginator with:

- A start date/datetime
- An end date/datetime
- A step interval (`timedelta`)

The paginator should automatically advance through each window, determine when iteration is complete, and integrate with the existing `BaseAPIPaginator` framework. This would eliminate the need for custom date-range iteration logic in individual taps and provide a consistent implementation across the SDK.

### Current Behavior

Singer SDK does not provide a date-range paginator.

When working with APIs that enforce a maximum date window per request, tap authors must implement their own logic to:

- Split a date range into smaller windows
- Advance between windows
- Handle final partial windows
- Manage timezone-aware datetimes
- Determine when pagination is complete

This logic is duplicated across taps and cannot leverage the existing paginator abstractions provided by the SDK.

### Affected Components

- **`singer_sdk/pagination.py`**
  - Contains the existing pagination framework and is the appropriate location for new `DateRangePaginator` and `DatetimeRangePaginator` implementations.

- **`singer_sdk/streams/rest.py`**
  - Provides the paginator integration pattern through `RESTStream.get_new_paginator()` and request generation methods.

- **`tests/core/rest/test_pagination.py`**
  - Requires new test coverage for date-range pagination behavior, boundary conditions, and datetime handling.

- **Existing tap implementations**
  - Taps that currently implement custom date-range iteration logic could be simplified to use the new paginator classes.

---

## Reproduction Process

### Environment Setup

The development environment can be set up using:

```bash
uv sync --all-groups --all-extras --all-packages
```

No special setup or workarounds were required. The SDK builds and runs successfully in a standard development environment.

### Steps to Reproduce

1. Review a tap that interacts with an API that limits the maximum date or datetime range per request (for example, weather, analytics, or reporting APIs).
2. Attempt to paginate through a larger date range using Singer SDK's built-in pagination classes.
3. Observe that no date-range paginator exists and that custom date iteration logic must be implemented within the tap.
4. Compare with existing paginator implementations such as `OffsetPaginator`, which provides fixed-step progression but only supports numeric offsets.

### Reproduction Evidence

- **Commit showing reproduction:** 
- **Screenshots/logs:** 
- **My findings:**
  - `BaseAPIPaginator` provides the core pagination lifecycle through `has_more()`, `get_next()`, and `continue_if_empty()`.
  - Existing paginator implementations support token-based, offset-based, header-based, and HATEOAS pagination strategies.
  - No paginator currently supports advancing through date or datetime ranges.
  - `OffsetPaginator` is the closest existing implementation, as it advances a token by a fixed increment and stops at a configured boundary.
  - For a date-range paginator, the next page token can be derived entirely from the current date and configured step interval, without requiring information from the API response.

---

## Solution Approach

### Analysis

The root issue is that Singer SDK does not currently include a pagination strategy for APIs that constrain data retrieval by date or datetime ranges.

Existing pagination abstractions in `BaseAPIPaginator` assume that page progression is either:

- Driven by API response state (e.g., tokens, cursors), or  
- Driven by simple numeric offsets (as in `OffsetPaginator`)

However, many real-world APIs enforce time-window constraints (e.g., "maximum 30 days per request"). These APIs do not provide pagination tokens; instead, pagination must be derived entirely from the client-side date range logic.

This creates a mismatch: the SDK’s abstraction layer does not cover a common deterministic pagination pattern where the next page is computed from a fixed `timedelta` step over a known start/end range.

### Proposed Solution

Introduce a new range-based pagination abstraction that handles deterministic progression over date and datetime intervals.

Key idea:

- Treat the pagination token as a `date` or `datetime`
- Advance the token using a fixed `timedelta`
- Stop when the token exceeds a configured end boundary
- Optionally expose computed window boundaries for request construction

This should be implemented as:

- A shared abstract base class (`_BaseRangePaginator`)
- Two concrete implementations:
  - `DateRangePaginator`
  - `DatetimeRangePaginator`

This design aligns with existing paginator patterns while extending coverage to time-window-based APIs.

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** The problem is the absence of a reusable paginator for APIs that require splitting a large date range into smaller fixed windows due to server-side limitations.


**Match:** Relevant existing patterns in the codebase:

- `OffsetPaginator` → advances by fixed increments (closest structural match)
- `BaseAPIPaginator` → defines lifecycle hooks (`has_more`, `get_next`, `continue_if_empty`)
- Existing pagination separation in `singer_sdk/pagination.py`

These show that deterministic pagination logic belongs in a dedicated paginator class rather than in stream implementations.

**Plan:** [Step-by-step implementation plan]
1. **Add `_BaseRangePaginator` to `singer_sdk/pagination.py`**
   - Generic over `date` and `datetime` types
   - Store:
     - `start_value`
     - `end_value`
     - `step` (`timedelta`)
   - Implement:
     - `has_more()` → compare current value to end boundary
     - `get_next()` → advance by step, clamp to end boundary
     - `current_window_end` helper for request construction

2. **Add `DateRangePaginator`**
   - Specialization for `datetime.date`
   - No additional logic beyond base behavior

3. **Add `DatetimeRangePaginator`**
   - Specialization for `datetime.datetime`
   - Validate timezone consistency (e.g., require both aware or both naive)

4. **Integrate with SDK exports**
   - Update `__all__` in `pagination.py`
   - Expose classes in public API if required

5. **Add tests in `tests/core/rest/test_pagination.py`**
   - Window progression correctness
   - End boundary clamping
   - Completion condition (`finished == True`)
   - Timezone-aware datetime behavior
   - Empty response handling with `continue_if_empty`

6. **Optional integration validation**
   - Add sample tap usage (e.g., Weather API history endpoint)
   - Verify correct request parameter generation (`start_date`, `end_date`)

**Implement:** [Link to your branch/commits as you work]

**Review:**

- [ ] Uses `from __future__ import annotations`
- [ ] Proper typing (`typing as t`)
- [ ] Follows existing `BaseAPIPaginator` conventions
- [ ] No breaking changes to existing pagination behavior
- [ ] Google-style docstrings included
- [ ] Public API exports updated correctly
- [ ] Tests cover edge cases (boundary + timezone)

**Evaluate:**

Verification strategy:

- Run full test suite:
  ```bash
  nox -s tests
  ```

- Run type checking:
  ```bash
  nox -t typing
  ```

- Manual validation:
  - Simulate a mock API requiring 30-day windows
  - Confirm paginator produces correct sequence of ranges
  - Ensure final window clamps correctly to `end_value`
  - Ensure iteration terminates properly without off-by-one errors

---

## Testing Strategy

### Unit Tests

- [ ] Test case 1: [Description]
- [ ] Test case 2: [Description]
- [ ] Test case 3: [Description]

### Integration Tests

- [ ] Integration scenario 1
- [ ] Integration scenario 2

### Manual Testing

[What you tested manually and results]

---

## Implementation Notes

### Week [X] Progress

[What you built this week, challenges faced, decisions made]

### Week [Y] Progress

[Continue documenting as you work]

### Code Changes

- **Files modified:** [List]
- **Key commits:** [Links to important commits]
- **Approach decisions:** [Why you chose certain approaches]

---

## Pull Request

**PR Link:** [GitHub PR URL when submitted]

**PR Description:** [Draft or final PR description - much of the content above can be adapted]

**Maintainer Feedback:**
- [Date]: [Summary of feedback received]
- [Date]: [How you addressed it]

**Status:** [Awaiting review / Iterating / Approved / Merged]

---

## Learnings & Reflections

### Technical Skills Gained

[What you learned technically]

### Challenges Overcome

[What was hard and how you solved it]

### What I'd Do Differently Next Time

[Reflection on your process]

---

## Resources Used

- [Link to helpful documentation]
- [Tutorial or Stack Overflow post that helped]
- [GitHub issues or discussions that helped]
