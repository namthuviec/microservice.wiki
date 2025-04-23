# Database 

<HTML><HEAD></HEAD><BODY><!--StartFragment --><p>You can structure a <strong>PostgreSQL</strong> database table to store calendar event bookings with relevant details. Here's an example schema:</p>
<h3><strong>Table: event_bookings</strong></h3>

Column Name | Data Type | Description
-- | -- | --
id | SERIAL PRIMARY KEY | Unique identifier for each event
project_name | VARCHAR(255) | Name of the associated project
start_date | TIMESTAMP | Event start date and time
end_date | TIMESTAMP | Event end date and time
note | TEXT | Additional details about the event


<h3><strong>Example Query to Create Table</strong></h3>
<pre><code class="language-sql">CREATE TABLE event_bookings (
    id SERIAL PRIMARY KEY,
    project_name VARCHAR(255) NOT NULL,
    start_date TIMESTAMP NOT NULL,
    end_date TIMESTAMP NOT NULL,
    note TEXT
);
</code></pre>
<p>Would you like help with queries to insert, update, or retrieve data from this structure? 🚀</p>
<!--EndFragment --></BODY></HTML>

<HTML><HEAD></HEAD><BODY><!--StartFragment --><p>You can create a <strong>projects</strong> table to store static project data and establish a relationship with the <code>event_bookings</code> table using a <strong>foreign key</strong>. Here's how you can structure it in PostgreSQL:</p>
<h3><strong>Table: projects</strong></h3>

Column Name | Data Type | Description
-- | -- | --
id | SERIAL PRIMARY KEY | Unique identifier for each project
name | VARCHAR(255) NOT NULL | Name of the project
description | TEXT | Details about the project


<h3><strong>Modify event_bookings to Link Projects</strong></h3>
<p>You'll want to <strong>replace</strong> <code>project_name</code> with a foreign key that references the <code>projects</code> table:</p>
<pre><code class="language-sql">CREATE TABLE projects (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT
);

CREATE TABLE event_bookings (
    id SERIAL PRIMARY KEY,
    project_id INT NOT NULL,
    start_date TIMESTAMP NOT NULL,
    end_date TIMESTAMP NOT NULL,
    note TEXT,
    FOREIGN KEY (project_id) REFERENCES projects(id) ON DELETE CASCADE
);
</code></pre>
<p>Now, each event booking is linked to a project by <code>project_id</code>. Would you like help with inserting data or retrieving it efficiently? 🚀</p>
<!--EndFragment --></BODY></HTML>


# Frontend

You can use the **React Calendar Library** (like `react-calendar` or `react-big-calendar`) to build an interactive view for your **event_bookings** while allowing users to filter events by **month, week, and day**. Here’s how to get started:  

### **1️⃣ Install Dependencies**  
Choose the library you want:  

#### **Option 1: react-calendar**
```bash
npm install react-calendar
```

#### **Option 2: react-big-calendar**
```bash
npm install react-big-calendar moment
```

### **2️⃣ Create the Calendar Component**  
A basic setup using `react-calendar` for filtering views:

```jsx
import React, { useState } from 'react';
import Calendar from 'react-calendar';
import 'react-calendar/dist/Calendar.css';

const EventCalendar = ({ events }) => {
    const [date, setDate] = useState(new Date());

    const filteredEvents = events.filter(event => 
        new Date(event.start_date).toDateString() === date.toDateString()
    );

    return (
        <div>
            <Calendar onChange={setDate} value={date} />
            <h3>Events on {date.toDateString()}</h3>
            {filteredEvents.map(event => (
                <div key={event.id}>
                    <strong>{event.note}</strong> - {event.start_date}
                </div>
            ))}
        </div>
    );
};

export default EventCalendar;
```

### **3️⃣ Adding Month, Week, Day View with `react-big-calendar`**
For more advanced filtering by **month, week, or day**, use `react-big-calendar`:

```jsx
import React, { useState } from 'react';
import { Calendar, Views, momentLocalizer } from 'react-big-calendar';
import moment from 'moment';
import 'react-big-calendar/lib/css/react-big-calendar.css';

const localizer = momentLocalizer(moment);

const EventCalendar = ({ events }) => {
    const [view, setView] = useState(Views.MONTH);

    return (
        <div>
            <Calendar
                localizer={localizer}
                events={events}
                startAccessor="start_date"
                endAccessor="end_date"
                views={[Views.MONTH, Views.WEEK, Views.DAY]}
                defaultView={view}
                onView={(newView) => setView(newView)}
            />
        </div>
    );
};

export default EventCalendar;
```

### **4️⃣ Fetch Event Data from Your API**
Modify your component to fetch event data from your **Spring Boot API**:

```jsx
import { useEffect, useState } from 'react';

const fetchEvents = async () => {
    const response = await fetch('http://localhost:8080/api/events');
    const data = await response.json();
    return data.map(event => ({
        ...event,
        start_date: new Date(event.start_date),
        end_date: new Date(event.end_date),
    }));
};

useEffect(() => {
    fetchEvents().then(setEvents);
}, []);
```

### **5️⃣ Run the Application**
Start your **Spring Boot** backend and React frontend, then test event filtering by switching between **month, week, and day views**.

Would you like to add features like **event creation, editing, or color-coded event types**? 🚀  

# Backend API

Great! Let’s break it down into three parts: **event filtering**, **UI styling with Bootstrap 5**, and **JWT authentication customization**.

---

### **1️⃣ Event Filtering**
To implement custom event filtering in **React** (using `react-big-calendar`), modify the **date filter logic**:

#### ✅ **Add Month, Week, and Day Filtering in React**
```jsx
import React, { useState } from "react";
import { Calendar, Views, momentLocalizer } from "react-big-calendar";
import moment from "moment";
import "react-big-calendar/lib/css/react-big-calendar.css";

const localizer = momentLocalizer(moment);

const EventCalendar = ({ events }) => {
  const [view, setView] = useState(Views.MONTH);

  const filteredEvents = events.filter(event => {
    const today = new Date();
    if (view === Views.MONTH) {
      return new Date(event.start_date).getMonth() === today.getMonth();
    } else if (view === Views.WEEK) {
      const start = moment().startOf("week");
      const end = moment().endOf("week");
      return moment(event.start_date).isBetween(start, end);
    } else if (view === Views.DAY) {
      return new Date(event.start_date).toDateString() === today.toDateString();
    }
  });

  return (
    <div>
      <h3>View Mode: {view}</h3>
      <Calendar
        localizer={localizer}
        events={filteredEvents}
        startAccessor="start_date"
        endAccessor="end_date"
        views={[Views.MONTH, Views.WEEK, Views.DAY]}
        defaultView={view}
        onView={(newView) => setView(newView)}
      />
    </div>
  );
};

export default EventCalendar;
```
Now users can filter events dynamically based on selected views (**Month, Week, Day**).

---

### **2️⃣ UI Styling with Bootstrap 5**
First, install **Bootstrap 5**:
```bash
npm install bootstrap
```
Import it in your `index.js`:
```jsx
import "bootstrap/dist/css/bootstrap.min.css";
```
#### ✅ **Improve UI Styling**
Modify components to use Bootstrap:
```jsx
<div className="container mt-4">
  <h3 className="text-primary">Event Calendar</h3>
  <button className="btn btn-success">Create Event</button>
</div>
```
Bootstrap classes like `container`, `text-primary`, and `btn btn-success` will make your UI cleaner and more responsive.

Would you like additional styling features, like **custom modals or event badges**?

---

### **3️⃣ JWT Authentication Customization**
By default, JHipster uses **JWT for authentication**. To **customize JWT rules**, modify `SecurityConfiguration.java`:

#### ✅ **Add Custom Role-Based Access**
```java
@Configuration
@EnableWebSecurity
public class SecurityConfiguration {
    
    @Bean
    public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
        http
            .authorizeHttpRequests()
            .requestMatchers("/api/events/**").hasRole("USER")  // Only users can access events
            .requestMatchers("/api/admin/**").hasRole("ADMIN")  // Admin-only routes
            .anyRequest().authenticated()
            .and()
            .oauth2ResourceServer(OAuth2ResourceServerConfigurer::jwt);
        
        return http.build();
    }
}
```
Now, only **authorized users** can access event-related APIs.

Would you like advanced authentication features, like **refresh tokens or custom claims**? 🚀

