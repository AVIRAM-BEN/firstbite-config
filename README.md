**First Bite Catering - Configuration**

Centralized configuration testing repository for **First Bite**, a school lunch ordering platform.

This repository stores publicly accessible JSON configuration data used by the First Bite website to manage school schedules, lunch menus, ordering restrictions, and availability.

**📁 Repository Structure**

```text
firstbite-config/
├── README.md
└── Firstbite-config V1.json
└── Firstbite-config V2.json
```

**Configuration**

The base `Firstbite-config V1.json` file contains:

**1. School Configuration**
- School identifiers and names
- School activation status
- Available ordering weekdays
- Holidays and school closures

**2. Ordering Rules**
- Minimum advance ordering requirements
- Maximum advance ordering windows
- School-specific ordering deadlines

**3. Lunch Menus**
- Daily menu themes
- Food items and descriptions
- Pricing in USD cents
- Item availability
- Allergen information

**4. Menu Exceptions**
- Date-specific menu adjustments
- Item additions and removals
- Reasons for menu modifications

**Website Integration**

The configuration is intended to be hosted through GitHub Pages and retrieved by the First Bite website using JavaScript.

```javascript
const response = await fetch(CONFIG_URL);
const config = await response.json();
```

This allows configuration updates without modifying the website's underlying interface code.

**Maintenance**

To update the configuration:

1. Open `firstbite-config.json`.
2. Modify the required configuration values.
3. Validate the JSON syntax.
4. Commit the changes.
5. Verify the updated configuration is accessible.

**Security**

This repository contains public configuration data only.

It Does not store:
- Customer information
- Payment credentials
- API secrets
- Private order records

Server-side validation is required before accepting orders or payments.

**Project Status**

**12/30/26 - Config Version Update - V2**

  First Bite V2 (Firstbite-config V2.json) has been added! It has passed initial testing and lunch scenarios, and the version introduces an improved interface and a more structured lunch-ordering experience. The updated frontend system on site includes school selection, an interactive calendar, and date availability handling. The next phase focuses on testing through GitHub Pages, resolving potential issues, and preparing for further integration.

  stay tuned!

**12/29/26 - Development**

  The First Bite ordering interface and its JSON-driven configuration system are currently being integrated.

---

**First Bite**  
School Lunch Ordering Platform
