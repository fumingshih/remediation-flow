# Remediation Flow - AI Agent Risk Management Prototype

A comprehensive single-page HTML prototype demonstrating risk remediation workflows for AI agents across multiple platforms. This prototype showcases a complete risk management system with agent monitoring, recommendation generation, credential management, and remediation task tracking.

## 🚀 Features

### **Agent Management**
- **Multi-Platform Support**: MS Copilot Studio, ServiceNow, Agentforce
- **Real-time Monitoring**: Track 303 agents across all platforms
- **Risk Detection**: Automated detection of security vulnerabilities
- **Agent Filtering**: Search and filter agents by platform, status, and risk level
- **Pagination**: Efficient navigation through large agent datasets

### **Recommendation System**
- **Intelligent Risk Assessment**: 6 unique recommendation types
- **Severity Classification**: Critical, High, Medium, Low risk levels
- **Impact Analysis**: Real-time agent impact calculations
- **Search & Sort**: Find recommendations by title and sort by severity
- **Interactive Cards**: Click to filter agents by recommendation

### **Remediation Workflow**
- **Bulk Selection**: Select multiple agents for remediation
- **Credential Verification**: Automatic credential validation
- **Action Confirmation**: Clear confirmation dialogs
- **Real-time Progress**: Live progress tracking during remediation
- **Error Handling**: Graceful failure management

### **Credential Management**
- **Multi-Platform Credentials**: Support for all agent platforms
- **Secure Storage**: Masked credential display
- **Vault Integration**: HashiCorp Vault support
- **Manual Entry**: Direct credential input
- **Expiration Management**: Automatic expiration tracking
- **Status Monitoring**: Valid/Expired credential status

### **Task Management**
- **Real-time Tracking**: Live progress updates
- **Status Monitoring**: Queued, In Progress, Completed, Failed
- **Task History**: Complete audit trail
- **Revoke Actions**: Time-limited rollback capability
- **Error Reporting**: Detailed failure information

### **Remediation Logs**
- **Per-Agent Logging**: Individual agent remediation tracking
- **Comprehensive Details**: Agent ID, name, detector, recommendation, date, status
- **Task Filtering**: Filter logs by specific remediation tasks
- **Status Filtering**: Filter by completed/failed remediations
- **Visual Indicators**: Color-coded status badges

## 📁 Project Structure

```
remediation-flow/
├── base.html              # Main prototype file (self-contained)
├── common-style.css       # Design system variables
├── PRD.md                # Product Requirements Document
├── recommendation-cards.md # Recommendation specifications
└── README.md             # This file
```

## 🛠️ Setup & Installation

### **Prerequisites**
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No additional dependencies required

### **Quick Start**
1. **Clone the repository**:
   ```bash
   git clone git@github.com:fumingshih/remediation-flow.git
   cd remediation-flow
   ```

2. **Open the prototype**:
   ```bash
   open base.html
   ```
   Or simply double-click `base.html` in your file explorer.

3. **Start exploring**:
   - Navigate between tabs: Agents, LLMs, Apps, Users
   - Explore recommendations in the right panel
   - Try the remediation workflow
   - Check out the task management features

## 🎯 Key Workflows

### **1. Risk Remediation Flow**
1. **View Recommendations**: Browse risk recommendations in the right panel
2. **Select Agents**: Click "Impact: X agents" to filter affected agents
3. **Initiate Remediation**: Click "Remediate" button
4. **Select Agents**: Choose specific agents for remediation
5. **Verify Credentials**: System checks for required credentials
6. **Confirm Action**: Review and confirm remediation action
7. **Monitor Progress**: Track real-time progress in task management
8. **View Results**: Check detailed logs in remediation logs tab

### **2. Credential Management**
1. **Add Credentials**: Click "Add Credential" in credential management
2. **Choose Type**: Select Manual Entry or Vault Integration
3. **Enter Details**: Provide platform, purpose, and credential details
4. **Set Expiration**: Configure expiration time (24h, 7d, 30d, custom)
5. **Save Credential**: Store securely for future use
6. **View/Delete**: Manage existing credentials

### **3. Task Monitoring**
1. **View Tasks**: Check task management panel
2. **Monitor Progress**: Watch real-time progress bars
3. **View Logs**: Click "View Logs" for detailed remediation history
4. **Filter Results**: Use task and status filters
5. **Revoke Actions**: Use revoke button for time-limited rollbacks

## 📊 Data Architecture

### **Mock Data Structure**
- **303 Agents**: Distributed across 3 platforms
- **6 Recommendations**: Unique risk types with realistic scenarios
- **9 Credentials**: Mix of manual and vault integration types
- **31 Remediation Logs**: Detailed per-agent tracking
- **6 Mock Tasks**: Various completion states and scenarios

### **Platform Distribution**
- **MS Copilot Studio**: 101 agents
- **ServiceNow**: 101 agents  
- **Agentforce**: 101 agents

### **Recommendation Types**
1. **Dormant Agent Detected**: Inactive agents across platforms
2. **Overly Permissive Agents Detected**: Excessive permissions
3. **Agent with No Authentication Detected**: Unauthenticated access
4. **Excessive Permissions Detected**: Over-privileged agents
5. **Inactive Agent Detected**: Long-term inactivity
6. **Admin Access Misuse Detected**: Admin privilege abuse

## 🎨 UI/UX Design

### **Design System**
- **Dark Theme**: Professional dark interface
- **Consistent Colors**: Severity-based color coding
- **Modern Typography**: Clean, readable fonts
- **Responsive Layout**: Adapts to different screen sizes
- **Interactive Elements**: Hover effects and transitions

### **Key Components**
- **Tab Navigation**: Clean tab switching
- **Data Tables**: Sortable, filterable tables with pagination
- **Modal Dialogs**: Confirmation and detail modals
- **Progress Indicators**: Real-time progress bars
- **Status Badges**: Visual status indicators
- **Search & Filter**: Advanced filtering capabilities

## 🔧 Technical Implementation

### **Single-Page Architecture**
- **Self-Contained**: All CSS and JavaScript inline
- **No Dependencies**: Pure HTML/CSS/JavaScript
- **Cross-Platform**: Works on any modern browser
- **Offline Capable**: No external resources required

### **JavaScript Features**
- **Event Delegation**: Efficient event handling
- **Dynamic Rendering**: Real-time UI updates
- **Data Management**: Comprehensive mock data system
- **State Management**: Task and credential state tracking
- **Error Handling**: Graceful error management

### **CSS Architecture**
- **CSS Variables**: Centralized design tokens
- **Grid Layout**: Modern CSS Grid for layouts
- **Flexbox**: Flexible component layouts
- **Responsive Design**: Mobile-friendly interfaces
- **Custom Properties**: Theme consistency

## 📈 Future Enhancements

### **Phase 2 Features**
- **Real API Integration**: Connect to actual agent platforms
- **Automated Remediation**: Policy-based auto-remediation
- **Advanced Analytics**: Risk trend analysis
- **Team Collaboration**: Multi-user support
- **Audit Reporting**: Comprehensive audit trails

### **Platform Extensions**
- **Additional Platforms**: Support for more agent platforms
- **Custom Detectors**: User-defined risk detection
- **Integration APIs**: Third-party system integration
- **Webhook Support**: Real-time notifications

## 🤝 Contributing

### **Development Setup**
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

### **Code Standards**
- **HTML**: Semantic, accessible markup
- **CSS**: BEM methodology, CSS variables
- **JavaScript**: ES6+, event delegation, modular functions
- **Documentation**: Clear comments and README updates

## 📝 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

For questions, issues, or feature requests:
- **GitHub Issues**: Create an issue in this repository
- **Documentation**: Check PRD.md for detailed requirements
- **Demo**: Open base.html to see the prototype in action

---

**Built with ❤️ for AI Agent Security Management** 