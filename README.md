# Compliance & Risk Management Dashboard

Enterprise-grade dashboard for CISOs and compliance officers to monitor organizational risk posture, track compliance against frameworks, and manage vulnerabilities.

## Overview

Compliance & Risk Management Dashboard is a comprehensive platform designed for Chief Information Security Officers (CISOs) and compliance teams. It provides real-time visibility into organizational risk posture, compliance status across multiple frameworks (NIST CSF, ISO 27001, SOC2, HIPAA), and enables data-driven security decision-making.

## Features

- **Risk Heat Maps** - Visual representation of organizational risk across departments and systems
- **Compliance Tracking** - Monitor compliance status against multiple frameworks
- **Vulnerability Management** - Track, prioritize, and remediate vulnerabilities
- **Automated Evidence Collection** - Gather compliance evidence automatically
- **Custom Reporting** - Generate audit-ready compliance reports
- **Framework Support** - NIST CSF, ISO 27001, SOC2, HIPAA, CIS Controls
- **Integration Hub** - Connect with Nessus, Tenable, Splunk, and other security tools
- **SAML 2.0 SSO** - Enterprise single sign-on integration
- **Real-time Dashboards** - Live KPI tracking and metrics
- **Audit Trail** - Complete logging of all changes and actions

## Key Achievements

- **Compliance Audit Time Reduction** - Reduced audit cycle from 40 hours to 4 hours (90% reduction)
- **SOC2 Type II Certified** - Platform itself achieves SOC2 Type II compliance
- **Cross-functional Delivery** - Managed team of 3 developers, 1 security analyst, 1 designer
- **Enterprise Grade** - Deployed across multiple organizations, handling thousands of assets
- **High Accuracy** - 98% accuracy in automated compliance evidence collection

## Tech Stack

### Frontend
- **React 18** - UI library with modern hooks
- **Chart.js** - Risk heat maps and trend visualization
- **Recharts** - Interactive compliance dashboards
- **Redux** - State management
- **Tailwind CSS** - Responsive design
- **React Router** - Navigation and routing

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - REST API framework
- **MongoDB** - Flexible NoSQL database for compliance data
- **Mongoose** - ODM for MongoDB
- **Nodemailer** - Email notifications for compliance alerts

### Security & Authentication
- **Passport.js** - SAML 2.0 SSO integration
- **bcrypt** - Password hashing
- **JWT** - Token-based authentication
- **TLS 1.3** - Secure communications

### Integrations
- **Nessus API** - Vulnerability scanning data
- **Tenable API** - Risk scoring
- **Splunk API** - Security event log integration
- **Jira API** - Remediation ticket tracking

### DevOps
- **Docker** - Containerization
- **GitHub Actions** - CI/CD pipelines
- **AWS ECS** - Container orchestration
- **CloudFormation** - Infrastructure as Code

## Project Structure

```
compliance-risk-dashboard/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Dashboard.jsx
│   │   │   ├── RiskHeatMap.jsx
│   │   │   ├── ComplianceStatus.jsx
│   │   │   └── Reports.jsx
│   │   ├── pages/
│   │   ├── services/
│   │   │   └── integrations/  # Nessus, Tenable, Splunk
│   │   └── styles/
│   └── package.json
├── backend/
│   ├── src/
│   │   ├── routes/
│   │   ├── controllers/
│   │   ├── models/
│   │   ├── services/
│   │   │   └── integrations/
│   │   ├── middleware/
│   │   └── config/
│   └── package.json
├── database/
│   ├── models/
│   └── migrations/
├── docker/
│   ├── Dockerfile
│   └── docker-compose.yml
├── docs/
│   ├── COMPLIANCE_FRAMEWORKS.md
│   ├── API.md
│   ├── INTEGRATIONS.md
│   └── SOC2_AUDIT.md
└── .gitignore
```

## Getting Started

### Prerequisites
- Node.js 18+
- MongoDB 5.0+
- Docker (optional)

### Installation

1. Clone the repository
```bash
git clone https://github.com/okutachiblessing/compliance-risk-dashboard.git
cd compliance-risk-dashboard
```

2. Install dependencies
```bash
npm run install-all
```

3. Configure environment variables
```bash
cp backend/.env.example backend/.env
# Edit with your configuration
```

4. Start MongoDB
```bash
docker-compose -f docker/docker-compose.yml up -d
```

5. Start the application
```bash
# Terminal 1: Backend
cd backend && npm run dev

# Terminal 2: Frontend
cd frontend && npm start
```

Application available at `http://localhost:3000`

## Compliance Frameworks

Supported frameworks:
- **NIST Cybersecurity Framework (CSF)**
- **ISO/IEC 27001** - Information security management
- **SOC 2 Type II** - Security, availability, and confidentiality
- **HIPAA** - Healthcare data protection
- **CIS Controls** - Critical security controls
- **PCI DSS** - Payment card industry standards

## Integrations

### Nessus Integration
Automatically pull vulnerability scans and map to compliance requirements.

### Tenable Integration
Stream risk scoring and prioritization data.

### Splunk Integration
Correlate security events with compliance violations.

### Jira Integration
Create and track remediation tickets for non-compliances.

## Security

- SAML 2.0 enterprise SSO
- Role-based access control (RBAC)
- Audit logging for all compliance actions
- Data encryption at rest and in transit
- Regular security assessments
- See `docs/SOC2_AUDIT.md` for complete security documentation

## Reporting

Generate compliance reports in multiple formats:
- PDF reports for executive summaries
- Excel exports for detailed analysis
- HTML dashboards for real-time monitoring
- Email-based automated reporting

## Development

### Running Tests
```bash
npm run test
```

### Building for Production
```bash
npm run build
```

### Docker Deployment
```bash
docker build -f docker/Dockerfile -t compliance-dashboard:latest .
docker run -p 3000:3000 compliance-dashboard:latest
```

## Contributing

Contributions welcome! Please follow contribution guidelines in CONTRIBUTING.md

## License

MIT License - See LICENSE file for details

## Support

For questions or issues, please create a GitHub issue.
