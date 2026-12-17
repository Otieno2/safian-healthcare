# Operations and Maintenance

## Routine maintenance

- Review application and hosting logs for errors.
- Monitor Supabase database usage, authentication events and Storage usage.
- Review order-processing failures and reconcile orders with the fulfilment process.
- Verify product stock and pricing with authorized staff.
- Review dependency security alerts and apply tested updates.
- Back up production data according to business retention and recovery requirements.
- Test account recovery and administrator access periodically.

## Backup and recovery

Use Supabase-supported backup and restore facilities for production data. Keep database backups separate from source-code archives. Document recovery objectives, responsible operators and the process for restoring a backup into a controlled environment.

## Support information

Public contact details are configurable in `src/lib/site-config.ts` and can be overridden using environment variables. Confirm the correct business phone, WhatsApp number, email and physical address before release.

## Known product roadmap items

The repository previously identified M-Pesa and card payment integrations, real-time order updates, PWA support, push notifications, email/SMS notifications, inventory management and multi-currency support as future enhancements. Treat these as planned work unless implementation and end-to-end operation have been verified.
