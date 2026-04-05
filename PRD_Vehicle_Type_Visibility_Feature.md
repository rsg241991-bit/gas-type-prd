# Product Requirements Document
## Vehicle Type Visibility Feature

**Document Version:** 1.0  
**Date Created:** April 5, 2026  
**Last Updated:** April 5, 2026  
**Status:** Draft  
**Owner:** Product Management - Uber Mobility  

---

## Executive Summary

This PRD outlines the development of a **Vehicle Type Visibility Feature** that enables riders to view the specific vehicle type (fuel type: CNG, petrol, diesel, electric, etc.) and key characteristics they will receive before confirming a booking. This transparency allows riders to make informed decisions based on their needs, particularly regarding luggage capacity and vehicle specifications.

---

## Problem Statement

### Current State
- Riders book rides without knowing the specific vehicle type or fuel type they will receive
- Users with heavy luggage or specific vehicle preferences cannot make informed booking decisions
- Environmental-conscious riders cannot prioritize CNG or electric vehicles
- Mismatch between rider expectations and actual vehicle provided leads to cancellations and poor experience

### User Pain Points
1. **Luggage Uncertainty:** Riders with large luggage don't know if booked vehicle can accommodate appropriately
2. **Environmental Preferences:** Users who prefer CNG/electric vehicles cannot filter before booking
3. **Surprise and Cancellations:** Riders discover vehicle type after matching with driver, leading to last-minute cancellations
4. **Experience Mismatch:** Premium riders may book standard vehicles unaware, or vice versa
5. **Trip Reliability:** Frequent cancellations due to vehicle type mismatch create unpredictability

---

## Goals & Success Metrics

### Primary Goals
1. **Increase Booking Confidence:** Reduce pre-confirmed cancellations by 15-20%
2. **Improve User Transparency:** 90% of riders see vehicle type information before confirmation
3. **Enable Conscious Choice:** Allow environmental and practical preferences to influence booking decisions
4. **Reduce Driver Cancellations:** Minimize mismatches that lead to driver-initiated cancellations by 10%

### Success Metrics
| Metric | Target | Measurement |
|--------|--------|-------------|
| Pre-confirmation Cancellation Rate Reduction | 15-20% | Decrease from baseline |
| Feature Adoption Rate | >80% | % of bookings where user views vehicle details |
| User Satisfaction (NPS) | +5-10 pts | Baseline comparison 30 days post-launch |
| Booking Conversion Rate | No decrease | Maintain existing conversion funnel |
| CNG/Green Vehicle Bookings | +10-15% | % of total bookings |
| Driver Satisfaction | No decrease | Survey baseline maintenance |
| Search-to-Confirmation Time | <5 min | Average booking completion time |

---

## Target Users

### Primary Users
- **Environmental Conscious Riders:** Users who prioritize CNG/electric vehicles for sustainability
- **Budget-Conscious Users:** Those factoring fuel type into trip cost calculations
- **Luggage-Heavy Travelers:** Airport trips, shifts, relocations requiring vehicle capacity planning
- **Business Travelers:** Corporate accounts needing predictable vehicle specifications

### Secondary Users
- **Airport/Rental Riders:** Frequent travelers with luggage needs
- **Carpool Passengers:** Multiple passengers with luggage considerations
- **Accessibility Users:** Those requiring specific vehicle types (low-floor, wheelchair accessible, etc.)

### User Personas

#### Persona 1: Eco-Conscious Emma
- Age: 28-35, Tech-savvy professional
- Motivation: Environmental impact, sustainability
- Needs: Easy visibility of green fuel options (CNG/electric)
- Pain Point: Cannot currently filter by fuel type

#### Persona 2: Luggage-Heavy Liam
- Age: 35-50, Business traveler
- Motivation: Accommodation for luggage, reliability
- Needs: Clear capacity indicators, trunk space visibility
- Pain Point: Frequent surprises with small vehicles for large baggage

#### Persona 3: Budget-Conscious Priya
- Age: 25-40, Price-sensitive
- Motivation: Transparent cost factors
- Needs: Fuel type visibility (CNG typically cheaper)
- Pain Point: Hidden cost variations based on vehicle type

---

## Feature Overview

### Core Functionality
The Vehicle Type Visibility Feature enables riders to:

1. **View Vehicle Details Before Confirmation**
   - Specific vehicle type (CNG, Petrol, Diesel, Electric, Hybrid)
   - Estimated luggage capacity
   - Number of seats
   - Year/model (if available)
   - Special features (AC, USB charging, etc.)
   - Vehicle image (aesthetic and categorical)

2. **Filter by Preferences (Optional MVP+)**
   - Filter available ride options by fuel type
   - Filter by luggage capacity
   - Filter by vehicle features
   - Set default preferences

3. **Discover Vehicle Information**
   - Hover/tap interactions showing detailed specs
   - Estimated luggage/bag capacity
   - Trunk dimensions (if premium/accessible)
   - Special features highlighted

4. **Make Informed Decisions**
   - Compare vehicle types at a glance
   - Understand pricing implications
   - Choose most suitable option
   - Proceed or adjust requirement

---

## Detailed Requirements

### Functional Requirements

#### FR1: Vehicle Type Display
- **When:** Immediately after service selection/before driver confirmation
- **Where:** Ride confirmation screen, pre-booking
- **Display Elements:**
  - Vehicle type label (e.g., "CNG Sedan", "Electric Hatchback", "Petrol SUV")
  - High-quality vehicle image/icon
  - Badge indicating fuel type with standardized color coding:
    - CNG: Green badge
    - Electric: Blue badge
    - Petrol: Red badge
    - Diesel: Brown badge
    - Hybrid: Purple badge
  - Brief specifications (2-3 top specs)
  - Estimated luggage capacity (visual indicator: 1-5 bag icons)

**Technical Specification:**
```
Vehicle Type Card Component:
- Vehicle Type: [String] {ENUM: CNG, PETROL, DIESEL, ELECTRIC, HYBRID, LPG}
- Luggage Capacity: [Integer] {1-5, mapped to actual liters: 150L, 300L, 450L, 600L, 750L}
- Seats: [Integer] {4, 6, 7}
- Image URL: [String] {CDN link, 400x300px minimum}
- Features Array: [String[]] {AC, USB, AUX, Phone Mount, Water Bottle, etc.}
- Year/Model: [String] {Optional for MVP}
```

#### FR2: Detailed View Modal
- **Action:** Tap on vehicle card to expand modal
- **Content:**
  - Full vehicle specifications
  - Fuel type with cost implications
  - Luggage capacity with visual diagram
  - Amenities/features list
  - Vehicle dimensions (trunk depth, length, width)
  - Special notes (e.g., "Good for airport trips")
  - "Choose This Vehicle" CTA button
  - "Browse Other Options" back button

#### FR3: Vehicle Comparison (MVP+)
- Display 2-3 available vehicle options for same route
- Allow side-by-side comparison
- Highlight differences in luggage capacity, fuel type, price
- One-tap selection

#### FR4: Filtering & Preferences (MVP+)
- New "Filters" button in ride booking flow
- Filter options:
  - Fuel Type: CNG, Electric, Petrol, All, etc.
  - Luggage Capacity: Small (1-2), Medium (3-4), Large (5)
  - Features: Accessibility, Premium, Budget, etc.
- Save default filters in user preferences
- Apply filters in real-time search results

#### FR5: Vehicle Capacity Estimation
- **Luggage Capacity UI Indicators:**
  - Visual bag icons (1-5 bags, colored fill on bag icons)
  - Text label: "Fits {X} standard suitcases + hand luggage"
  - Estimated liters display (for detailed modal)
  - Icons for specific items: golf bag, wheelchair, bike, etc.

#### FR6: Information Density Management
- **Booking Screen:** Show essential info (type, capacity, price, image)
- **Detailed Modal:** Show comprehensive info (dimensions, amenities, etc.)
- **Comparison View:** Show differentiation highlights

### Non-Functional Requirements

#### NFR1: Performance
- Vehicle type display loads within 200ms of service selection
- Modal opens within 300ms
- Filter application updates results within 500ms
- No impact on current ride search/confirmation latency

#### NFR2: Data Freshness
- Vehicle type/availability updated in real-time from fleet management system
- At most 30-second lag between fleet status change and app display
- Capacity data refreshed every 5 minutes

#### NFR3: Reliability
- 99.5% uptime for vehicle type display feature
- Graceful fallback if vehicle data unavailable (show generic category)
- No blocking of ride booking if feature unavailable

#### NFR4: Accessibility
- WCAG 2.1 AA compliance
- Screen reader compatible labels for vehicle types
- High contrast color indicators for fuel types
- Keyboard navigation support

#### NFR5: Localization
- Vehicle type translations for all supported markets
- Luggage capacity units adapted by region (liters vs cubic feet)
- Fuel type terminology localized
- Date/time formats per locale

---

## User Experience & Interaction Flow

### Primary Flow: Ride Booking with Vehicle Visibility

```
1. User Opens Uber App
   ↓
2. Enters Pickup & Destination
   ↓
3. Selects Service Category (UberGo, UberX, Uber Comfort, etc.)
   ↓
4. [NEW] Vehicle Type Display Screen
   - Shows available vehicle type(s) for selected service
   - Displays: Vehicle image, type (CNG/Petrol), luggage capacity, price estimate
   - Option: View details (modal) or proceed
   ↓
5a. [Path A] User Satisfied → Confirm Ride
    ↓
    Proceed to driver matching

5b. [Path B] User Clicks "View Details"
    ↓
    [NEW] Detailed Vehicle Modal
    - Full specs, amenities, capacity diagram
    - "Choose This Vehicle" button
    ↓
    Confirm Ride & Proceed

5c. [Path C] User Unsatisfied → Browse Options (MVP+)
    ↓
    [NEW] Vehicle Selection Screen
    - Show 2-3 alternative options if available
    - Filter options by fuel type/capacity
    ↓
    Select preferred vehicle type
    ↓
    Confirm Ride & Proceed

6. Driver Matching Begins
   ↓
7. Ride Confirmed
```

### Filter Application Flow (MVP+)

```
1. User in Booking Flow
   ↓
2. Taps "Filters" button
   ↓
3. Filter Modal Opens
   - Fuel Type Selector: CNG, Electric, Petrol, All
   - Luggage Capacity: Small, Medium, Large
   - Save as Default (toggle)
   ↓
4. User Selects Preferences
   ↓
5. Applies Filters
   ↓
6. Search Results Update
   - Show matching vehicle types only
   - Display how many options available
   ↓
7. User Selects & Confirms
```

### Information Architecture

```
Booking Screen (Existing)
├── Pickup Location
├── Destination
├── Service Selection
└── [NEW] Vehicle Type Section
    ├── Vehicle Cards (1-3 options)
    │   ├── Vehicle Image
    │   ├── Type Label (CNG/Petrol/etc.)
    │   ├── Fuel Type Badge
    │   ├── Luggage Capacity (icon display)
    │   ├── Price Estimate
    │   └── [>] View Details Link
    ├── [NEW] Filters Button
    │   └── Filter Modal
    │       ├── Fuel Type
    │       ├── Luggage Capacity
    │       └── Save Defaults
    └── Confirm/Continue Button
```

---

## Design Specifications

### Visual Design Elements

#### Vehicle Type Badges
- **CNG:** Green (Hex: #22C55E), Icon: Leaf or Gas pump
- **Electric:** Blue (Hex: #3B82F6), Icon: Lightning bolt
- **Petrol:** Red (Hex: #EF4444), Icon: Fuel pump
- **Diesel:** Brown (Hex: #92400E), Icon: Fuel pump
- **Hybrid:** Purple (Hex: #A855F7), Icon: Combined icon

#### Luggage Capacity Indicators
- Bag icon series (1-5), filled progressively
- Color: Primary brand color (Uber black or app theme)
- Corresponding labels:
  - 1 bag: Up to 1 small luggage
  - 2 bags: 1 medium luggage
  - 3 bags: 1 large luggage + 1 medium
  - 4 bags: 2 large luggage
  - 5 bags: 2 large luggage + extra

#### Vehicle Images
- High-quality, angled vehicle photos (3/4 profile view)
- Consistent styling across all vehicle types
- Size: 400x300px minimum (web), responsive for mobile
- CDN hosted for optimal load times
- Fallback: Vector icon if actual photo unavailable

### Screen Layouts

#### Mobile Layout (Primary)
- Vehicle card: Full width, ~280px height
- Stacked layout for multiple options
- Expandable modal for detailed view
- Bottom sheet or overlay for filters

#### Desktop/Web Layout
- Vehicle cards in 2-3 column grid
- Side panel for detailed view
- Horizontal scroll for multiple options

---

## Technical Architecture

### Data Model

#### Vehicle Type Object
```json
{
  "vehicleTypeId": "uuid",
  "serviceCategory": "UBER_GO | UBER_X | UBER_COMFORT | UBER_XL",
  "fuelType": "CNG | PETROL | DIESEL | ELECTRIC | HYBRID | LPG",
  "model": "Vehicle Model String",
  "year": 2024,
  "seats": 4,
  "luggageCapacity": {
    "liters": 450,
    "standardSuitcases": 2,
    "buckets": 3,
    "bagLevel": 3
  },
  "dimensions": {
    "trunkDepth": 65,
    "trunkWidth": 150,
    "trunkHeight": 85
  },
  "features": ["AC", "USB", "AUX", "Phone Mount"],
  "imageUrl": "https://cdn.uber.com/vehicles/...",
  "isAccessible": false,
  "isPremium": false,
  "estimatedCostMultiplier": 1.0,
  "availability": "AVAILABLE | LIMITED | UNAVAILABLE",
  "regions": ["US", "IN", "CA"],
  "active": true,
  "createdAt": "2024-01-15T10:00:00Z",
  "updatedAt": "2024-04-05T14:30:00Z"
}
```

#### User Preference Object
```json
{
  "userId": "uuid",
  "vehiclePreferences": {
    "preferredFuelTypes": ["CNG", "ELECTRIC"],
    "minLuggageCapacity": 3,
    "requiredFeatures": ["AC"],
    "accessibilityRequired": false
  },
  "lastSelectedVehicleType": "CNG",
  "createdAt": "2024-03-01T10:00:00Z",
  "updatedAt": "2024-04-05T14:30:00Z"
}
```

### API Endpoints (Proposed)

#### Get Available Vehicle Types
```
GET /api/v2/vehicles/available-types
Query Parameters:
  - serviceCategory: string (UBER_GO, UBER_X, etc.)
  - pickupLat: number
  - pickupLng: number
  - destinationLat: number
  - destinationLng: number
  - filters?: { fuelType[], minCapacity, features[] }

Response:
{
  "vehicleTypes": [VehicleType],
  "recommendations": [VehicleType],
  "count": number
}
```

#### Get Vehicle Type Details
```
GET /api/v2/vehicles/{vehicleTypeId}
Response:
{
  "vehicleType": VehicleType,
  "costEstimate": number,
  "estimatedWaitTime": number,
  "availabilityPercentage": number
}
```

#### Save User Vehicle Preferences
```
POST /api/v2/user/vehicle-preferences
Body:
{
  "preferredFuelTypes": string[],
  "minLuggageCapacity": number,
  "requiredFeatures": string[],
  "accessibilityRequired": boolean
}
Response:
{
  "success": boolean
}
```

### Integration Points

1. **Fleet Management System:** Real-time vehicle type availability and specifications
2. **Pricing Engine:** Cost multipliers based on vehicle type
3. **User Preferences Service:** Store and retrieve vehicle preferences
4. **Analytics Platform:** Track feature usage, user interactions
5. **A/B Testing Platform:** Test different UI variations and messaging
6. **Localization Service:** Vehicle type translations and regional adaptations

---

## Implementation Roadmap

### Phase 1: MVP (Weeks 1-4)
**Focus:** Core visibility of vehicle types with basic information

- [ ] Design vehicle type display component
- [ ] Backend API for vehicle type data
- [ ] Database schema for vehicle types & user preferences
- [ ] Mobile UI implementation (Android & iOS)
- [ ] Vehicle type selection on booking screen
- [ ] Detailed modal for vehicle information
- [ ] Analytics instrumentation
- **Deliverable:** Vehicle type visibility on booking confirmation screen

**Launch Markets:** US (2-3 cities), India (Delhi, Mumbai)

### Phase 2: MVP+ (Weeks 5-8)
**Focus:** Filtering and preferences, improved UX

- [ ] Filtering UI (fuel type, luggage capacity)
- [ ] Multi-vehicle comparison feature
- [ ] Save & apply default preferences
- [ ] Enhanced vehicle images and videos
- [ ] A/B testing framework setup
- [ ] Performance optimization
- [ ] Additional language support
- **Deliverable:** Filtering + Preferences saved

**Expansion:** 5-10 additional cities

### Phase 3: Enhanced Experience (Weeks 9-12)
**Focus:** Personalization, discovery, engagement

- [ ] Personalized vehicle recommendations
- [ ] Vehicle availability forecasting
- [ ] Loyalty program integration (prefer eco-friendly vehicles)
- [ ] Integration with in-app messaging for preferences
- [ ] "Green Trip" badge for CNG/Electric selections
- [ ] Analytics dashboard for product insights
- [ ] Accessibility features enhancement
- **Deliverable:** Personalization & recommendations

**Expansion:** Global rollout to all markets

### Phase 4: Advanced Features (Post-Launch)
**Focus:** Sustainability, premium experiences

- [ ] Carbon footprint calculator per vehicle type
- [ ] Environmental impact dashboard
- [ ] Vehicle waitlist/pre-booking for preferred types
- [ ] Fleet partnership badges (Tesla for electric, etc.)
- [ ] Integration with corporate sustainability goals
- [ ] Historical vehicle type preference analytics

---

## Metric Tracking & Analytics

### Key Events to Track

```
Events:
1. vehicle_type_displayed
   - Attributes: vehicleType, serviceCategory, count_options

2. vehicle_type_details_viewed
   - Attributes: vehicleType, sourceScreen

3. vehicle_filter_applied
   - Attributes: filterType, filterValue

4. vehicle_selection_completed
   - Attributes: selectedVehicleType, comparisonShown

5. booking_completion
   - Attributes: vehicleType, fuelType, rideID

6. ride_cancellation
   - Attributes: vehicleType, cancelledBy (USER | DRIVER), reason

7. user_preference_saved
   - Attributes: preferredFuelTypes, capacity, features

8. vehicle_capacity_decision
   - Attributes: userLuggageAmount, selectedVehicleCapacity
```

### Dashboard KPIs
1. **Feature Adoption:** % of rides showing vehicle type info
2. **Engagement:** % of users viewing detailed vehicle info
3. **Filtering Adoption:** % of users applying filters
4. **Conversion Impact:** Pre-confirmation cancellation rate change
5. **Fuel Type Distribution:** % of bookings by fuel type
6. **Environmental Impact:** Total CNG/Electric rides enabled
7. **User Satisfaction:** NPS change post-feature

---

## Risk Assessment & Mitigation

### Risk 1: Reduced Booking Conversion
**Risk Level:** High  
**Probability:** Medium (10-15%)  
**Impact:** Revenue impact if users abandon bookings due to limited preferred vehicle types

**Mitigation:**
- Ensure vehicle type option is always available for booking (graceful fallback to generic)
- A/B test feature rollout to measure conversion impact early
- Design to encourage selection, not discourage
- Provide "I'm flexible" option as default
- Monitor closely first 2 weeks post-launch and be ready to adjust

### Risk 2: Driver Dissatisfaction
**Risk Level:** High  
**Probability:** Low (5%)  
**Impact:** Driver experience degradation if they feel typecast or pressured

**Mitigation:**
- Communicate benefits to driver community before launch
- Ensure driver app doesn't show selection biases
- Monitor driver NPS and feedback channels
- Driver compensation remains fair across all vehicle types

### Risk 3: Data Quality Issues
**Risk Level:** High  
**Probability:** Medium (15-20%)  
**Impact:** Inaccurate vehicle information leads to user dissatisfaction

**Mitigation:**
- Implement strict data validation on vehicle type inputs
- Regular data quality audits
- Automated reconciliation with fleet management system
- User feedback loop for reporting incorrect info

### Risk 4: Performance Degradation
**Risk Level:** Medium  
**Probability:** Medium (10-15%)  
**Impact:** Slower booking flow reduces conversion

**Mitigation:**
- Load vehicle data asynchronously
- Implement caching strategies
- CDN for vehicle images
- Performance monitoring and alerting
- Load testing before launch

### Risk 5: Unequal Market Readiness
**Risk Level:** Medium  
**Probability:** Medium (15%)  
**Impact:** Feature not applicable in all markets (e.g., CNG availability)

**Mitigation:**
- Market-specific rollout based on vehicle type availability
- Start with India (highest CNG adoption)
- Adapt feature for available vehicle types per market
- Regional customization of fuel types shown

### Risk 6: Unintended User Segmentation
**Risk Level:** Medium  
**Probability:** Low (5-10%)  
**Impact:** Feature enables discriminatory targeting or biased impressions

**Mitigation:**
- Regular fairness audits of vehicle type distribution
- Ensure all vehicle types have equitable representation
- Diversity monitoring in recommendations
- Ethics review before full rollout

---

## Success Criteria (Go/No-Go Decision)

### Pre-Launch Checklist
- [ ] Vehicle type data accuracy >95% in test markets
- [ ] Feature latency <300ms for vehicle type display
- [ ] Mobile UI passes accessibility audit (WCAG 2.1 AA)
- [ ] A/B test shows conversion impact <2% negative
- [ ] Driver NPS remains stable (±3 points)
- [ ] Backend infrastructure tested for peak loads (2x)
- [ ] All analytics events instrumented and validated
- [ ] Documentation complete for support teams

### Post-Launch Evaluation (Week 2)
- [ ] Feature adoption >50% of riders
- [ ] Pre-confirmation cancellation rate decreased or stable
- [ ] No major bugs or critical issues reported
- [ ] Vehicle availability/accuracy >95%
- [ ] Performance metrics within acceptable range
- [ ] User satisfaction NPS >0 change

### Go/No-Go Criteria
**Go:** If adoption >50%, cancellation rate stable/decreased, and no critical issues  
**No-Go:** If adoption <25%, conversion dropped >3%, or major quality issues  
**Iterate:** Minor issues, fix and continue rollout

---

## Future Enhancements & Considerations

### Short-Term (Post-Launch)
1. **Vehicle Video Integration:** 360° or walkthrough videos of vehicle interiors
2. **Real-Time Availability:** Show estimated wait time by vehicle type
3. **Pre-Trip Vehicle Preview:** Allow user to see assigned vehicle photo 30s before arrival
4. **Sustainability Metrics:** Carbon footprint per vehicle type
5. **Driver Ratings by Vehicle:** Show avg rating/reviews for each vehicle type

### Medium-Term
1. **Vehicle Reservation:** Allow users to "reserve" preferred vehicle type for premium
2. **Luggage Service Integration:** Prompt luggage assistance for users selecting capacity
3. **Environmental Challenges:** Gamified tracking of eco-friendly ride selections
4. **Corporate Sustainability:** Integration with enterprise accounts tracking ESG goals
5. **Smart Recommendations:** ML-based recommendations based on historical bookings

### Long-Term Vision
1. **Vehicle Preferences in Profile:** Permanent vehicle preference setups with auto-application
2. **Subscription Tiers:** Premium tier includes "Always CNG" or "Always Premium Vehicle"
3. **Vehicle Waitlisting:** Users pre-book specific vehicle type for future need
4. **Fleet Integration:** Direct integration with rideshare fleet partners (brands, models)
5. **Autonomous Vehicle Support:** Preparation for AV integration and specialized categories

---

## Stakeholder Alignment

### Product & Design
- **Goal:** Enhance user transparency and decision-making
- **Owner:** Product Manager (You)
- **Timeline:** 4 weeks MVP, 8 weeks MVP+

### Engineering & Infrastructure
- **Goal:** Build scalable, performant API layer for vehicle data
- **Owner:** Engineering Manager
- **Requirements:** Latency <300ms, 99.5% uptime

### Data Science & Analytics
- **Goal:** Instrument feature and measure impact
- **Owner:** Analytics Lead
- **Deliverables:** Event tracking, dashboards, weekly reports

### Driver Operations
- **Goal:** Manage driver communication and ensure satisfaction
- **Owner:** Driver Operations Lead
- **Action:** Pre-launch driver education campaign

### Legal & Compliance
- **Goal:** Ensure feature complies with regulations
- **Owner:** Legal Counsel
- **Review:** Data privacy, accessibility compliance

### Marketing & Communications
- **Goal:** Build awareness and adoption
- **Owner:** Marketing Manager
- **Timeline:** Launch announcement week 4

---

## Appendices

### Appendix A: Glossary
- **CNG:** Compressed Natural Gas - fuel type using natural gas
- **Vehicle Type:** Classification combining fuel type and vehicle category
- **Luggage Capacity:** Trunk space measured in liters and/or suitcase equivalents
- **Pre-Confirmation:** Before user confirms ride booking
- **Service Category:** Uber service tier (UberGo, UberX, etc.)
- **NPS:** Net Promoter Score (customer satisfaction metric)
- **MVP:** Minimum Viable Product (core feature set)
- **A/B Testing:** Controlled experimentation comparing two UX versions

### Appendix B: Current Vehicle Type Matrix (Example)

| Service | CNG Available | Petrol | Diesel | Electric | Capacity |
|---------|---------------|--------|---------|----------|----------|
| UberGo  | Yes (✓)       | Yes    | -       | -        | 3 bags   |
| UberX   | Yes (✓)       | Yes    | Yes     | -        | 3 bags   |
| Comfort | -             | Yes    | Common  | -        | 4 bags   |
| XL      | -             | Yes    | Yes     | -        | 5 bags   |
| Premier | -             | Yes    | -       | Available| 4 bags   |

### Appendix C: Localization Checklist
- [ ] Vehicle type names translated in all supported languages
- [ ] Fuel type badges culturally appropriate
- [ ] Luggage units adapted (liters vs cubic feet)
- [ ] Regional vehicle availability documented
- [ ] Price implications by fuel type explained
- [ ] Driver communication in local languages
- [ ] Support team trained on vehicle type info
- [ ] Testing in 3+ language/region combinations

### Appendix D: Accessibility Requirements
- WCAG 2.1 AA compliance mandatory
- Color coding not sole means of identifying fuel type (use text + icon)
- Screen reader labels for all vehicle elements
- Keyboard navigation throughout
- Adequate contrast ratios (4.5:1 for text)
- Touch targets minimum 48x48 pixels
- Alternative text for vehicle images
- Form labels and instructions clear

### Appendix E: Sample User Testing Questions
1. How quickly could you identify your preferred vehicle type?
2. Did the luggage capacity indicators help your decision?
3. Would you prefer more/less detail before confirming?
4. Did filters help you find what you wanted?
5. Would this feature influence your future bookings?
6. Any information confusing or missing?
7. How likely would you recommend this feature?

---

## Document History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | Apr 5, 2026 | Product Team | Initial PRD creation |

---

## Approval Sign-Off

| Role | Name | Date | Signature |
|------|------|------|-----------|
| Product Manager | [Your Name] | - | - |
| Design Lead | [Design Lead] | - | - |
| Engineering Lead | [Eng Lead] | - | - |
| Analytics Lead | [Analytics Lead] | - | - |
| Driver Operations | [Operations Lead] | - | - |

---

**End of Document**
