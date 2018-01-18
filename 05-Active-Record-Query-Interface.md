1. Frage ein Datensatz ab, der alle Einträge der Tabelle "Liste" geordnet nach "datum" zurück gibt.
2. Nenne minestens 4 finder Methoden des Active Record Query Interface.



































Antworten:

1. 
Liste.order(:datum)
# OR
Liste.order("datum")

2.
find
create_with
distinct
eager_load
extending
from
group
having
includes
joins
left_outer_joins
limit
lock
none
offset
order
preload
readonly
references
reorder
reverse_order
select
where

