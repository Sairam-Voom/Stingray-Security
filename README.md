// Section Navigation
function showSection(sectionId) {
    // Hide all sections
    const sections = document.querySelectorAll('.section');
    sections.forEach(section => section.classList.remove('active'));
    
    // Remove active class from buttons
    const buttons = document.querySelectorAll('.nav-btn');
    buttons.forEach(btn => btn.classList.remove('active'));
    
    // Show selected section
    document.getElementById(sectionId).classList.add('active');
    
    // Add active class to clicked button
    event.target.classList.add('active');
}

// Encryption Functions
async function encryptData() {
    const plaintext = document.getElementById('plain-text').value;
    if (!plaintext) {
        alert('Please enter data to encrypt');
        return;
    }
    
    try {
        const result = await APIClient.encryptData(plaintext);
        document.getElementById('encrypted-text').value = result.encrypted;
        showAlert('Data encrypted successfully!', 'success');
    } catch (error) {
        showAlert('Encryption failed: ' + error.message, 'error');
    }
}

async function hashPassword() {
    const password = document.getElementById('password-input').value;
    if (!password) {
        alert('Please enter a password');
        return;
    }
    
    try {
        const result = await APIClient.hashPassword(password);
        document.getElementById('hashed-password').value = result.hashed;
        showAlert('Password hashed successfully!', 'success');
    } catch (error) {
        showAlert('Hashing failed: ' + error.message, 'error');
    }
}

// Firewall Functions
async function addFirewallRule() {
    const rule = {
        rule_id: document.getElementById('rule-id').value,
        source_ip: document.getElementById('source-ip').value || '*',
        dest_ip: document.getElementById('dest-ip').value || '*',
        port: parseInt(document.getElementById('port').value) || 0,
        protocol: document.getElementById('protocol').value,
        action: document.getElementById('action').value,
        priority: 100,
        description: 'Custom firewall rule'
    };
    
    if (!rule.rule_id) {
        alert('Please enter a rule ID');
        return;
    }
    
    try {
        await APIClient.addFirewallRule(rule);
        document.getElementById('firewall-form').reset();
        loadFirewallRules();
        showAlert('Firewall rule added successfully!', 'success');
    } catch (error) {
        showAlert('Failed to add rule: ' + error.message, 'error');
    }
}

async function blockIP() {
    const ip = document.getElementById('block-ip').value;
    const reason = document.getElementById('block-reason').value;
    
    if (!ip) {
        alert('Please enter an IP address');
        return;
    }
    
    try {
        await APIClient.blockIP(ip, reason);
        document.getElementById('block-ip').value = '';
        document.getElementById('block-reason').value = '';
        refreshStatus();
        showAlert(`IP ${ip} blocked successfully!`, 'success');
    } catch (error) {
        showAlert('Failed to block IP: ' + error.message, 'error');
    }
}

async function loadFirewallRules() {
    try {
        const result = await APIClient.getFirewallRules();
        const rulesDiv = document.getElementById('firewall-rules');
        
        if (result.rules.length === 0) {
            rulesDiv.innerHTML = '<p>No firewall rules configured</p>';
            return;
        }
        
        let html = '<table style="width: 100%; border-collapse: collapse;">';
        html += '<tr style="background: rgba(255,107,53,0.2);"><th>Rule ID</th><th>Source</th><th>Dest</th><th>Port</th><th>Action</th></tr>';
        
        result.rules.forEach(rule => {
            html += `<tr style="border-bottom: 1px solid #415A77;">
                <td>${rule.rule_id}</td>
                <td>${rule.source_ip}</td>
                <td>${rule.dest_ip}</td>
                <td>${rule.port}</td>
                <td><span class="status-${rule.action.toLowerCase()}">${rule.action}</span></td>
            </tr>`;
        });
        html += '</table>';
        
        rulesDiv.innerHTML = html;
    } catch (error) {
        showAlert('Failed to load firewall rules: ' + error.message, 'error');
    }
}

// Threat Detection Functions
async function detectThreats() {
    const data = document.getElementById('threat-input').value;
    if (!data) {
        alert('Please enter data to scan');
        return;
    }
    
    try {
        const result = await APIClient.detectThreats(data);
        const resultsDiv = document.getElementById('threat-results');
        
        if (result.threats_detected) {
            let html = '<h4 style="color: #D32F2F;">⚠️ Threats Detected!</h4>';
            result.threats.forEach(threat => {
                html += `<div style="margin: 10px 0; padding: 10px; background: rgba(211,47,47,0.2); border-radius: 5px;">
                    <strong>${threat.type}</strong> - Severity: <span class="status-${threat.severity.toLowerCase()}">${threat.severity}</span>
                </div>`;
            });
            resultsDiv.innerHTML = html;
        } else {
            resultsDiv.innerHTML = '<p style="color: #2E7D32;">✓ No threats detected</p>';
        }
    } catch (error) {
        showAlert('Threat detection failed: ' + error.message, 'error');
    }
}

async function loadThreatLog() {
    try {
        const result = await APIClient.getThreatLog();
        const logDiv = document.getElementById('threat-log');
        
        if (result.threats.length === 0) {
            logDiv.innerHTML = '<p>No threats logged</p>';
            return;
        }
        
        let html = '<div style="max-height: 300px; overflow-y: auto;">';
        result.threats.slice(-10).reverse().forEach(threat => {
            const color = threat.level === 'CRITICAL' ? '#D32F2F' : threat.level === 'HIGH' ? '#F57C00' : '#FF6B35';
            html += `<div style="margin: 10px 0; padding: 10px; background: rgba(0,0,0,0.3); border-left: 4px solid ${color}; border-radius: 5px;">
                <strong>${threat.type}</strong> - ${threat.level}
                <br><small>${threat.timestamp}</small>
                <br><em>${threat.description}</em>
            </div>`;
        });
        html += '</div>';
        
        logDiv.innerHTML = html;
    } catch (error) {
        showAlert('Failed to load threat log: ' + error.message, 'error');
    }
}

// Data Protection Functions
async function anonymizeData() {
    try {
        const dataStr = document.getElementById('data-to-anonymize').value;
        const fieldsStr = document.getElementById('fields-to-anonymize').value;
        
        const data = JSON.parse(dataStr);
        const fields = fieldsStr.split(',').map(f => f.trim());
        
        const result = await APIClient.anonymizeData(data, fields);
        document.getElementById('anonymized-result').value = JSON.stringify(result.anonymized_data, null, 2);
        showAlert('Data anonymized successfully!', 'success');
    } catch (error) {
        showAlert('Anonymization failed: ' + error.message, 'error');
    }
}

async function logDataAccess() {
    const userId = document.getElementById('user-id').value;
    const dataId = document.getElementById('data-id').value;
    const accessType = document.getElementById('access-type').value;
    
    if (!userId || !dataId) {
        alert('Please fill in all fields');
        return;
    }
    
    try {
        await APIClient.logDataAccess(userId, dataId, accessType);
        document.getElementById('user-id').value = '';
        document.getElementById('data-id').value = '';
        showAlert('Data access logged successfully!', 'success');
    } catch (error) {
        showAlert('Failed to log access: ' + error.message, 'error');
    }
}

// Network Monitoring Functions
async function analyzePacket() {
    try {
        const packetStr = document.getElementById('packet-data').value;
        const packetData = JSON.parse(packetStr);
        
        const result = await APIClient.analyzePacket(packetData);
        const resultDiv = document.getElementById('packet-analysis-result');
        
        let html = '<h4>Packet Analysis Result:</h4>';
        html += '<pre style="background: rgba(0,0,0,0.3); padding: 10px; border-radius: 5px; overflow-x: auto;">';
        html += JSON.stringify(result.analysis, null, 2);
        html += '</pre>';
        
        resultDiv.innerHTML = html;
        showAlert('Packet analyzed successfully!', 'success');
    } catch (error) {
        showAlert('Packet analysis failed: ' + error.message, 'error');
    }
}

async function loadPacketStats() {
    try {
        const result = await APIClient.getPacketStats();
        const statsDiv = document.getElementById('packet-stats');
        
        let html = '<h4>Network Packet Statistics:</h4>';
        html += `<p>Total Packets: <strong>${result.total_packets || 0}</strong></p>`;
        html += `<p>Analyzed: <strong>${result.analyzed_packets || 0}</strong></p>`;
        html += `<p>Suspicious: <strong style="color: #FF6B35;">${result.suspicious_packets || 0}</strong></p>`;
        html += `<p>Protocols: <strong>${result.protocols ? result.protocols.join(', ') : 'N/A'}</strong></p>`;
        
        statsDiv.innerHTML = html;
    } catch (error) {
        showAlert('Failed to load packet stats: ' + error.message, 'error');
    }
}

async function validateTLS() {
    const hostname = document.getElementById('hostname').value;
    const port = parseInt(document.getElementById('tls-port').value) || 443;
    
    if (!hostname) {
        alert('Please enter a hostname');
        return;
    }
    
    try {
        const result = await APIClient.validateCertificate(hostname, port);
        const resultDiv = document.getElementById('tls-result');
        
        let html = '<h4>TLS Certificate Validation:</h4>';
        if (result.valid) {
            html += `<p style="color: #2E7D32;">✓ Certificate is valid</p>`;
            html += `<p>TLS Version: <strong>${result.tls_version}</strong></p>`;
        } else {
            html += `<p style="color: #D32F2F;">✗ Certificate validation failed</p>`;
            html += `<p>Error: <strong>${result.error}</strong></p>`;
        }
        
        resultDiv.innerHTML = html;
    } catch (error) {
        showAlert('TLS validation failed: ' + error.message, 'error');
    }
}

// System Status Functions
async function refreshStatus() {
    try {
        const result = await APIClient.getSystemStatus();
        const statusDiv = document.getElementById('status-info');
        
        let html = `<p>Status: <span class="status-${result.system === 'healthy' ? 'healthy' : 'critical'}">${result.system.toUpperCase()}</span></p>`;
        html += `<p>Firewall: ${result.firewall_enabled ? '✓ Enabled' : '✗ Disabled'}</p>`;
        html += `<p>IDS: ${result.ids_enabled ? '✓ Enabled' : '✗ Disabled'}</p>`;
        html += `<p>Active Threats: <span style="color: #FF6B35;">${result.active_threats}</span></p>`;
        html += `<p>Firewall Rules: ${result.firewall_rules}</p>`;
        html += `<p>Blocked IPs: <span style="color: #D32F2F;">${result.blocked_ips}</span></p>`;
        
        statusDiv.innerHTML = html;
        
        // Update metric displays
        document.getElementById('threat-count').textContent = result.active_threats;
        document.getElementById('rule-count').textContent = result.firewall_rules;
        document.getElementById('blocked-ip-count').textContent = result.blocked_ips;
    } catch (error) {
        console.error('Failed to refresh status:', error);
    }
}

// Utility Functions
function showAlert(message, type = 'info') {
    // Simple alert - you can enhance this with a toast notification
    const alertColor = type === 'success' ? '#2E7D32' : type === 'error' ? '#D32F2F' : '#FF6B35';
    const oldAlert = document.getElementById('alert-box');
    if (oldAlert) oldAlert.remove();
    
    const alertBox = document.createElement('div');
    alertBox.id = 'alert-box';
    alertBox.style.cssText = `
        position: fixed;
        top: 20px;
        right: 20px;
        background: ${alertColor};
        color: white;
        padding: 15px 20px;
        border-radius: 5px;
        z-index: 9999;
        animation: slideIn 0.3s ease-out;
    `;
    alertBox.textContent = message;
    document.body.appendChild(alertBox);
    
    setTimeout(() => alertBox.remove(), 3000);
}

// Auto-refresh status on page load
document.addEventListener('DOMContentLoaded', () => {
    refreshStatus();
    loadFirewallRules();
    loadThreatLog();
    loadPacketStats();
    
    // Refresh status every 30 seconds
    setInterval(refreshStatus, 30000);
});
