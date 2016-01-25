# Bobril CTX vs Bobflux State

## Typical usage of Bobril Context
 * for "every temporary data" which could not be replicated 
 * dragging - temporary positions should be stored in context
 * animations - temporary positions should be stored in context
 * input focus - temporary focus state (if you don't use css selectors)
 * current input value - input value should be propagated to state after editing is done (e.g. on focus out)

## Typical usage of Bobflux state
 * data which has been fetched from server
 * data which are prepared for server
 * meta data for layouts
  * error queues
  * dialogs
  * notification queues

## Ambiguous/unclear situations
 * state in URL
  * don't duplicate data in state which are in URL as parameters
  * if it's unnecessary the URL parameters would be winner.
  * How to pass URL parameters into actions? By action parameters.