- Full functionality:
correct EMA38 and
EMA100 per window
and correct buy/sell
advisories for all
subscribed symbols,
with no significant
issues.
  - Verify this with tests

- Processes the entire
week of data
smoothly, sustaining
high throughput
with low and stable
latency
  - Add the entire week of data and test throughput

- Scales effectively
across all exchanges
and event volumes,
including peak rates
and the long-tail
symbol distribution,
with capacity for
further increases
(more symbols,
more subscribers,
more resources).

- Well-reasoned
exploration of the
design space
supported by
measurements,
and/or a smart
visualization that
makes the query
results directly
interpretable
(Section 3.4 of the
project description).
  - Show peak rates / average rates for symbols
  - Write something about how that influences design

- Well-architected
system design that
handles complex
event processing,
real-time
requirements, and
scalability.

- Detailed explanation
covering all
implementation
aspects, including
event handling,
windowing and
EMA state,
crossover detection,
normalization, and
metadata usage.

- Comprehensive
evaluation:
correctness,
throughput and
latency under load,
scalability across
exchanges and with
varying resources
(CPU/GPU
utilization), and
handling of long-tail
distributions.

- Professionally
written, clear, and
logically structured,
with a strong focus
on dataset analysis.
Follows the template
and page limit.

# Other things to do before submission
- [ ] Make README human readable