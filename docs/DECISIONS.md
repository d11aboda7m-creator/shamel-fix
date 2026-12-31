# Decisions

Approved by the project owner. These fill gaps in `docs/PLAN.md` and take precedence over it.

1. **Excel import of stock**: items are matched by code. For an existing item, the import updates name,
   cost and profit % only and never changes its quantity. New quantities go through "add received
   quantity". Importing the same file twice therefore changes no stock.
2. **Materials cost at closing**: calculated from the order's materials. The manager can edit it. The
   final figure is stored with the order and is the one used for net profit.
3. **Technician without an appointment**: the order status is `assigned`.
4. **Supabase account**: created under the client's email from the start.
