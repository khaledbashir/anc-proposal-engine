# ANC Proposal Engine - Project Bible

> **Last Updated**: March 2026
> **Maintained by**: Development Team

---

## Table of Contents

1. [Overview](#overview)
2. [Document Modes](#document-modes)
3. [Branding & Styling](#branding--styling)
4. [PDF Section Structure](#pdf-section-structure)
5. [Component Architecture](#component-architecture)
6. [Toggle System](#toggle-system)
7. [File Reference](#file-reference)
8. [Implementation Patterns](#implementation-patterns)

---

## Overview

The ANC Proposal Engine is a professional document generation system for ANC Sports, designed to create proposals, contracts, LOIs, and budget documents for LED screen and sports technology projects.

### Core Features
- Multi-mode document generation (Budget, Proposal, LOI, Contract)
- LED screen cost estimation
- PDF export with branded templates
- Section toggle system for customizable output
- Real-time preview

---

## Document Modes

The system supports four document types, each with specific sections and exhibits:

### 1. Budget Mode
Simple cost breakdown document.
- Line items with quantities and rates
- Subtotal/Total calculations
- Basic header/footer

### 2. Proposal Mode
Full proposal document with exhibits.
- **Exhibit A**: Technical Specifications
- **Exhibit B**: Scope of Work
- Cover page with project details
- Pricing breakdown
- Payment terms

### 3. LOI (Letter of Intent) Mode
Streamlined letter format.
- Project summary
- Key terms outline
- Intent to proceed section
- Signature block

### 4. Contract Mode
Comprehensive legal document.
- **Exhibit A**: Technical Specifications
- **Exhibit B**: Scope of Work
- **Exhibit C**: Terms and Conditions
- Full pricing details
- Payment schedule
- Signature blocks

---

## Branding & Styling

### Color Palette

```css
/* ANC Primary Colors */
--anc-primary: #003366;      /* Deep Navy - Headers, borders, primary actions */
--anc-accent: #C4D600;       /* Lime Green - Highlights, CTAs */

/* Neutral Colors */
--background-light: #fafafa; /* zinc-50 */
--background-dark: #09090b;  /* zinc-950 */
--text-primary: #1f2937;     /* gray-800 */
--text-secondary: #6b7280;   /* gray-500 */
--border: #e4e4e7;           /* zinc-200 */
```

### Typography

```css
/* Font Family */
font-family: 'Arial', 'Outfit', sans-serif;

/* Heading Sizes */
.exhibit-header: 18px, font-weight: 600;
.section-header: 16px, font-weight: 600;
.body-text: 14px, font-weight: 400;
.small-text: 12px, font-weight: 400;
```

### Exhibit Header Styling (Blue Left Border)

The standard styling for exhibit section headers uses a blue left border accent:

```jsx
// Exhibit Header Pattern
<div className="border-l-4 border-primary pl-4 my-6">
  <h3 className="text-lg font-semibold text-primary font-['Arial']">
    Exhibit C: Terms and Conditions
  </h3>
</div>
```

**CSS Classes:**
- `border-l-4` - 4px left border
- `border-primary` - ANC Deep Navy (#003366)
- `pl-4` - 16px padding after border
- `my-6` - 24px vertical margin
- `text-primary` - Primary navy text color
- `font-semibold` - Semi-bold weight
- `font-['Arial']` - Arial font family

---

## PDF Section Structure

### Contract Mode Sections

```
┌──────────────────────────────────────────────┐
│ HEADER (Logo, Company Info)                  │
├──────────────────────────────────────────────┤
│ BILL TO / BILL FROM                          │
├──────────────────────────────────────────────┤
│ DOCUMENT DETAILS (Date, Number, etc.)        │
├──────────────────────────────────────────────┤
│ LINE ITEMS TABLE                             │
├──────────────────────────────────────────────┤
│ TOTALS (Subtotal, Tax, Discount, Total)      │
├──────────────────────────────────────────────┤
│ ▌ EXHIBIT A: TECHNICAL SPECIFICATIONS        │  ← Blue left border
│   • Screen specs, pixel pitch, dimensions    │
├──────────────────────────────────────────────┤
│ ▌ EXHIBIT B: SCOPE OF WORK                   │  ← Blue left border
│   • Installation details, timeline           │
├──────────────────────────────────────────────┤
│ ▌ EXHIBIT C: TERMS AND CONDITIONS            │  ← Blue left border
│   1. Payment Terms                           │
│   2. Warranty                                │
│   3. Limitations                             │
│   (2-column layout, numbered sections)       │
├──────────────────────────────────────────────┤
│ PAYMENT INFORMATION                          │
├──────────────────────────────────────────────┤
│ SIGNATURE BLOCK                              │
└──────────────────────────────────────────────┘
```

### Terms & Conditions Structure

The Terms & Conditions section uses a 2-column layout with numbered sections:

```
┌─────────────────────────┬─────────────────────────┐
│ 1. PAYMENT TERMS        │ 4. WARRANTY             │
│    Payment is due...    │    Manufacturer's...    │
├─────────────────────────┼─────────────────────────┤
│ 2. DELIVERY             │ 5. LIMITATION OF        │
│    Products will be...  │    LIABILITY            │
├─────────────────────────┼─────────────────────────┤
│ 3. ACCEPTANCE           │ 6. GOVERNING LAW        │
│    Upon delivery...     │    This agreement...    │
└─────────────────────────┴─────────────────────────┘
```

---

## Component Architecture

### Form Components (UI)

```
app/components/invoice/
├── InvoiceForm.tsx          # Main form with wizard
├── InvoiceMain.tsx          # Layout wrapper
├── InvoiceActions.tsx       # PDF actions sidebar
└── form/
    ├── Charges.tsx          # Toggle switches for optional sections
    ├── sections/
    │   ├── BillFromSection.tsx
    │   ├── BillToSection.tsx
    │   ├── InvoiceDetails.tsx
    │   ├── Items.tsx
    │   ├── PaymentInformation.tsx
    │   ├── InvoiceSummary.tsx
    │   └── TermsAndConditions.tsx    # NEW: T&C section
    └── wizard/
        ├── WizardStep.tsx
        ├── WizardProgress.tsx
        └── WizardNavigation.tsx
```

### PDF Templates

```
app/components/templates/invoice-pdf/
├── InvoiceTemplate1.tsx     # Default template
├── InvoiceTemplate2.tsx     # Alternative template
├── InvoiceLayout.tsx        # Layout wrapper
├── DynamicInvoiceTemplate.tsx
└── sections/
    ├── ExhibitHeader.tsx        # NEW: Reusable exhibit header
    ├── TechnicalSpecs.tsx       # Exhibit A content
    ├── ScopeOfWork.tsx          # Exhibit B content
    └── TermsAndConditions.tsx   # Exhibit C content
```

### Contexts

```
contexts/
├── ChargesContext.tsx       # Toggle state for charges
├── InvoiceContext.tsx       # Invoice state
├── DocumentModeContext.tsx  # NEW: Document mode state
└── PDFSectionsContext.tsx   # NEW: PDF section toggles
```

---

## Toggle System

### How Toggles Work

1. **State Management**: React Context holds boolean switches
2. **UI Component**: Switch components control state
3. **Conditional Render**: Sections render based on switch state
4. **Form Cleanup**: useEffect clears values when toggled off

### Toggle Pattern

```typescript
// 1. Context definition
const [showTermsAndConditions, setShowTermsAndConditions] = useState(false);

// 2. UI Switch
<Switch
  checked={showTermsAndConditions}
  onCheckedChange={setShowTermsAndConditions}
/>

// 3. Conditional render in PDF
{showTermsAndConditions && (
  <TermsAndConditionsSection content={details.termsAndConditions} />
)}

// 4. Cleanup effect
useEffect(() => {
  if (!showTermsAndConditions) {
    setValue("details.termsAndConditions", "");
  }
}, [showTermsAndConditions]);
```

### Available PDF Section Toggles

| Section | Default | Document Modes |
|---------|---------|----------------|
| Technical Specs | ON | Proposal, Contract |
| Scope of Work | ON | Proposal, Contract |
| Terms & Conditions | ON | Contract only |
| Payment Information | ON | All |
| Signature | ON | All |
| Total in Words | ON | All |
| Discount | OFF | All |
| Tax | OFF | All |
| Shipping | OFF | All |

---

## File Reference

### Key Files

| File | Purpose |
|------|---------|
| `lib/schemas.ts` | Zod validation schemas |
| `types.ts` | TypeScript type definitions |
| `contexts/ChargesContext.tsx` | Toggle state management |
| `app/components/invoice/form/Charges.tsx` | Toggle UI switches |
| `app/components/templates/invoice-pdf/InvoiceTemplate1.tsx` | PDF template |
| `tailwind.config.ts` | ANC color definitions |
| `i18n/locales/en.json` | Translation strings |

### Adding New PDF Sections

1. **Schema** (`lib/schemas.ts`):
   ```typescript
   const InvoiceDetailsSchema = z.object({
     // ... existing fields
     termsAndConditions: fieldValidators.stringOptional,
     showTermsAndConditions: z.boolean().optional(),
   });
   ```

2. **Context** (`contexts/PDFSectionsContext.tsx`):
   ```typescript
   const [showTermsAndConditions, setShowTermsAndConditions] = useState(true);
   ```

3. **Toggle UI** (`app/components/invoice/form/PDFSectionToggles.tsx`):
   ```typescript
   <Switch
     checked={showTermsAndConditions}
     onCheckedChange={setShowTermsAndConditions}
   />
   ```

4. **PDF Section** (`app/components/templates/invoice-pdf/sections/TermsAndConditions.tsx`):
   ```typescript
   const TermsAndConditionsSection = ({ content }) => (
     <div className="border-l-4 border-primary pl-4 my-6">
       <h3 className="text-lg font-semibold text-primary font-['Arial']">
         Exhibit C: Terms and Conditions
       </h3>
       <div className="mt-4 grid grid-cols-2 gap-4 text-sm">
         {content}
       </div>
     </div>
   );
   ```

---

## Implementation Patterns

### Exhibit Header Component

```jsx
// components/templates/invoice-pdf/sections/ExhibitHeader.tsx
const ExhibitHeader = ({ letter, title }) => (
  <div className="border-l-4 border-[#003366] pl-4 my-6">
    <h3 className="text-lg font-semibold text-[#003366] font-['Arial']">
      Exhibit {letter}: {title}
    </h3>
  </div>
);
```

### Terms & Conditions with Numbered Sections

```jsx
// components/templates/invoice-pdf/sections/TermsAndConditions.tsx
const TermsAndConditionsSection = ({ sections, showSectionNumbers }) => (
  <div className="border-l-4 border-[#003366] pl-4 my-6">
    <h3 className="text-lg font-semibold text-[#003366] font-['Arial']">
      Exhibit C: Terms and Conditions
    </h3>
    <div className="mt-4 grid grid-cols-2 gap-x-6 gap-y-4 text-sm font-['Arial']">
      {sections.map((section, index) => (
        <div key={index}>
          {showSectionNumbers && (
            <span className="font-semibold">{index + 1}. </span>
          )}
          <span className="font-semibold">{section.title}</span>
          <p className="mt-1 text-gray-700">{section.content}</p>
        </div>
      ))}
    </div>
  </div>
);
```

### Empty State for Missing Content

```jsx
{!termsAndConditions?.length ? (
  <p className="text-gray-400 italic">No terms and conditions found</p>
) : (
  <TermsAndConditionsSection sections={termsAndConditions} />
)}
```

---

## Development Workflow

### Adding a New Section

1. Update schema in `lib/schemas.ts`
2. Add toggle state in context
3. Create toggle switch UI
4. Create PDF section component
5. Add to PDF template conditionally
6. Update locale files for translations
7. Test all document modes

### Testing PDF Output

```bash
# Run dev server
npm run dev

# Navigate to /
# Fill form and click "Generate PDF"
# Verify section renders correctly
```

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | Mar 2026 | Initial release with Contract mode T&C |
| 0.9.0 | Feb 2026 | Added Document Modes support |
| 0.8.0 | Jan 2026 | ANC branding applied |

---

## Contact

For questions or updates to this Bible, contact the development team.
