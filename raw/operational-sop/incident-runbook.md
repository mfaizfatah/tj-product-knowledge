# Incident Runbook

**Audience:** Owner, Admin Event, DevOps, Support  
**Purpose:** Panduan jika terjadi gangguan sistem/operasional.

## 1. WA/Email Failed

```text
1. Check notification log.
2. Check provider response.
3. Retry if safe.
4. If still failed, support uses manual resend/japri.
5. Mark incident if widespread.
```

## 2. Scanner Down

```text
1. Check internet/device.
2. Use manual ticket code input.
3. If offline queue exists, store locally.
4. Escalate to Admin/DevOps.
5. Reconcile attendance after event.
```

## 3. Payment Callback Failed

```text
1. Check callback log.
2. Check transaction reference.
3. Mark need manual check if needed.
4. DevOps retry job if safe.
5. Finance audit manual correction.
```

## 4. API/Database Error

```text
1. Check API health.
2. Check error logs.
3. Identify affected module.
4. Rollback if deployment related.
5. Notify operational admin if event impacted.
```

## 5. Wrong Role Access

```text
1. Revoke incorrect role.
2. Check audit log.
3. Check accessed data.
4. Notify Owner/Super Admin if sensitive.
5. Fix role assignment policy.
```

## 6. Storage Almost Full

```text
1. Check storage usage.
2. Identify temporary/export/large files.
3. Clean temporary files.
4. Compress official media.
5. Review upload policy.
```

## 7. Public Communication

If event impacted:

```text
- Owner/Admin decides message.
- Support sends participant communication.
- Avoid technical jargon.
- Provide next action clearly.
```
