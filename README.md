OFFLINE HUMAN ATTENTION MAPPING TOOL

Complete Technical Documentation

====================================================================================================

TABLE OF CONTENTS

====================================================================================================

SECTION 1: PROJECT OVERVIEW

1.1 Introduction to the Tool
1.2 Core Purpose and Objectives
1.3 Fundamental Design Principles
1.4 Target User Base
1.5 Key System Highlights
1.6 Problem Statement Analysis
1.7 Solution Approach

SECTION 2: SYSTEM ARCHITECTURE

2.1 High-Level Architectural Overview
2.2 Component Hierarchy and Relationships
2.3 Data Flow Architecture
2.4 Technology Stack Breakdown
2.5 Platform Compatibility Matrix
2.6 Multi-Threading Architecture
2.7 Event-Driven Design Patterns
2.8 Memory Management Strategy

SECTION 3: CORE FUNCTIONALITY DEEP DIVE

3.1 Activity Tracking Engine
3.1.1 Keyboard Activity Monitoring
3.1.1.1 Timestamp-based Recording
3.1.1.2 Modifier Key Handling
3.1.1.3 Event Filtering Logic
3.1.1.4 Rate Limiting Mechanisms

3.2 Attention State Mapping System
3.2.1 State Classification Framework
3.2.1.1 Focused State Definition
3.2.1.2 Active State Definition
3.2.1.3 Idle State Definition
3.2.1.4 Fragmented State Definition

3.3 Visual Analytics Engine
3.3.1 Live Heatmap Generation
3.3.1.1 Grid-Based Mapping
3.3.1.2 Intensity Calculation
3.3.1.3 Color Gradient System
3.3.1.4 Real-Time Updates
3.3.1.5 Screen Coordinate Mapping

3.4 Data Management System
3.4.1 Session Management
3.4.1.1 Session Creation
3.4.1.2 Session Termination
3.4.1.3 Session Storage
3.4.1.4 Session Retrieval
3.4.1.5 Session Clearing

SECTION 4: USER INTERFACE DESIGN

4.1 Main Window Layout
4.1.1 Header Section
4.1.1.1 Title Display
4.1.1.2 Status Indicator
4.1.1.3 Visual Branding Elements

4.2 Control Panel (Left Column)
4.2.1 Recording Controls
4.2.1.1 Start/Stop Button
4.2.1.2 Visual State Indicators
4.2.1.3 Button Styling

4.3 Visualization Panel (Center Column)
4.3.1 Live Heatmap Canvas
4.3.1.1 Canvas Dimensions
4.3.1.2 Grid Overlay
4.3.1.3 Legend Display
4.3.1.4 Update Mechanism

4.4 Statistics Panel (Right Column)
4.4.1 Active Window Display
4.4.1.1 Window Title Truncation
4.4.1.2 Update Frequency
4.4.1.3 Fallback Display

SECTION 5: ALGORITHMS AND CALCULATIONS

5.1 Focus Score Algorithm
5.1.1 Activity Score Calculation
5.1.1.1 Events Per Minute Formula
5.1.1.2 Scaling Factors
5.1.1.3 Upper Bounds

5.2 Heatmap Intensity Algorithm
5.2.1 Grid Generation
5.2.1.1 Cell Dimension Calculation
5.2.1.2 Coordinate Mapping
5.2.1.3 Boundary Handling

5.3 Window Activity Analysis
5.3.1 Duration Tracking
5.3.1.1 Accumulation Method
5.3.1.2 Session Start/End Handling
5.3.1.3 Switch Point Calculation

SECTION 6: EVENT PROCESSING SYSTEM

6.1 Event Queue Architecture
6.1.1 Queue Implementation
6.1.1.1 Thread-Safe Queue
6.1.1.2 Queue Size Management
6.1.1.3 Overflow Prevention

6.2 Real-Time Event Handling
6.2.1 Keyboard Event Binding
6.2.1.1 Global Key Detection
6.2.1.2 Modifier Key Filtering
6.2.1.3 Timestamp Recording

6.3 Background Monitoring Thread
6.3.1 Thread Implementation
6.3.1.1 Daemon Thread Configuration
6.3.1.2 Sleep Intervals
6.3.1.3 Resource Management

SECTION 7: PLATFORM-SPECIFIC IMPLEMENTATIONS

7.1 Windows Implementation
7.1.1 ctypes Integration
7.1.1.1 Windows API Functions
7.1.1.2 Handle Management
7.1.1.3 Error Handling

7.2 macOS Implementation
7.2.1 AppKit Integration
7.2.1.1 NSWorkspace Usage
7.2.1.2 Active Application Detection
7.2.1.3 Application Name Extraction

7.3 Linux Implementation
7.3.1 Xlib Integration
7.3.1.1 X Server Connection
7.3.1.2 Window Property Retrieval
7.3.1.3 Event Handling

7.4 Cross-Platform Fallback
7.4.1 Generic Window Tracking
7.4.1.1 Timestamp-Based Naming
7.4.1.2 Limited Functionality Mode
7.4.1.3 User Notification

SECTION 8: DATA STRUCTURES AND FORMATS

8.1 Session Data Structure
8.1.1 Session Metadata
8.1.1.1 Session ID Format
8.1.1.2 Start/End Timestamps
8.1.1.3 Total Event Count

8.2 Event Structure Format
8.2.1 Keyboard Event
{
'type': 'keyboard',
'key': 'A',
'char': 'a',
'time': 1234567890.123
}

8.3 JSON Storage Format
8.3.1 File Structure
8.3.1.1 Root Array of Sessions
8.3.1.2 Session Objects
8.3.1.3 Indentation and Readability

SECTION 9: VISUALIZATION DETAILS

9.1 Live Heatmap Implementation
9.1.1 Canvas Setup
9.1.1.1 Dimensions and Background
9.1.1.2 Border Styling
9.1.1.3 Update Scheduling

9.2 Timeline Visualization
9.2.1 Canvas Configuration
9.2.1.1 Fixed Height (60px)
9.2.1.2 Background Color
9.2.1.3 Border Style

9.3 Detailed Heatmap Analysis
9.3.1 Popup Window Design
9.3.1.1 Window Dimensions (900×700)
9.3.1.2 Tabbed Interface
9.3.1.3 Canvas Dimensions (800×550)

9.4 Timeline Graph Generation
9.4.1 Graph Structure
9.4.1.1 X-Axis (Time) with 6 Markers
9.4.1.2 Y-Axis (Intensity) with 5 Levels
9.4.1.3 Bar Chart Representation

9.5 Window Activity Chart
9.5.1 Data Aggregation
9.5.1.1 Cross-Session Collection
9.5.1.2 Count Accumulation
9.5.1.3 Duration Accumulation
9.5.1.4 Top 8 Window Selection

9.6 Activity Distribution Pie Chart
9.6.1 Data Collection
9.6.1.1 Keyboard Event Count
9.6.1.2 Mouse Click Count
9.6.1.3 Mouse Movement Count
9.6.1.4 Window Switch Count

SECTION 10: SETTINGS AND CONFIGURATION

10.1 Idle Threshold Configuration
10.1.1 Default Value (30 seconds)
10.1.2 Adjustable Range (5-120 seconds)
10.1.3 Real-Time Update Mechanism
10.1.4 Impact on Idle Detection
10.1.5 User Interface Control

10.2 Focus Threshold Configuration
10.2.1 Default Value (120 seconds)
10.2.2 Adjustable Range (30-300 seconds)
10.2.3 Update Handling
10.2.4 Effect on Focus Scoring
10.2.5 Visual Feedback

10.3 Visual Settings
10.3.1 Color Scheme Configuration
10.3.1.1 Primary Colors
10.3.1.2 Status Colors
10.3.1.3 Chart Colors

SECTION 11: DATA PERSISTENCE

11.1 File Storage System
11.1.1 Data File Location
11.1.1.1 Default Path (Application Directory)
11.1.1.2 Filename (complete_attention_data.json)
11.1.1.3 File Creation Process

11.2 Session History Management
11.2.1 Session List Display
11.2.1.2 Format (Session X: HH:MM DD/MM)

SECTION 12: ERROR HANDLING AND RECOVERY

12.1 Exception Handling Strategy
12.1.1 Platform-Specific Errors
12.1.1.1 Missing Libraries
12.1.1.2 Permission Issues
12.1.1.3 API Failures

12.2 Graceful Degradation
12.2.1 Tracking Capabilities
12.2.1.2 Fallback Window Naming
12.2.1.3 Limited Functionality Mode

SECTION 13: PERFORMANCE OPTIMIZATION

13.1 Memory Management
13.1.1 Event Storage Limits
13.1.1.1 Mouse Position Limit (2000)
13.1.1.2 Event Collection Bounds
13.1.1.3 Circular Buffer Approach

13.2 Threading Optimization
13.2.1 Queue Size Management
13.2.1.1 Bounded Queue
13.2.1.2 Overflow Prevention
13.2.1.3 Batch Processing

SECTION 14: PRIVACY AND SECURITY

14.1 Data Privacy Features
14.1.1 No Content Recording
14.1.1.1 Keyboard (Timestamps Only)
14.1.1.2 No Screen Capture
14.1.1.3 Window Titles Only

14.2 Security Considerations
14.2.1 No External Communications
14.2.1.1 No Network Sockets
14.2.1.2 No API Calls
14.2.1.3 No Telemetry

SECTION 15: INSTALLATION AND DEPENDENCIES

15.1 System Requirements
15.1.1 Minimum Requirements
15.1.1.1 Python 3.6 or Higher
15.1.1.2 100MB Free Disk Space
15.1.1.3 1GB RAM Recommended
15.1.1.4 Any Modern CPU

15.2 Installation Steps
15.2.1 Basic Installation
15.2.1.1 Python Installation Check
15.2.1.2 Script Download
15.2.1.3 Direct Execution

15.3 Running the Application
15.3.1 Command Line
15.3.1.1 python attention_mapper.py
15.3.1.2 python3 attention_mapper.py

SECTION 16: TROUBLESHOOTING GUIDE

16.1 Common Issues and Solutions
16.1.1 Window Tracking Not Working
16.1.1.1 Check Platform Support
16.1.1.2 Install Required Libraries
16.1.1.3 Permission Configuration

16.2 Platform-Specific Issues
16.2.1 Windows
16.2.1.1 Antivirus Interference
16.2.1.2 UAC Permissions
16.2.1.3 Terminal Encoding

SECTION 17: USE CASES AND APPLICATIONS

17.1 Personal Productivity Analysis
17.1.1 Study Session Optimization
17.1.2 Work Pattern Recognition
17.1.3 Distraction Identification
17.1.4 Focus Improvement Tracking

17.2 Research Applications
17.2.1 Attention Span Studies
17.2.2 Human-Computer Interaction
17.2.3 Workflow Analysis
17.2.4 Multitasking Research

17.3 Educational Settings
17.3.1 Student Self-Assessment
17.3.2 Learning Behavior Analysis
17.3.3 Study Technique Evaluation
17.3.4 Time Management Training

SECTION 18: FUTURE ENHANCEMENTS

18.1 Planned Features
18.1.1 Advanced Analytics
18.1.1.1 Pattern Recognition Algorithms
18.1.1.2 Trend Analysis
18.1.1.3 Predictive Modeling

18.2 Technical Improvements
18.2.1 Performance Optimizations
18.2.1.1 Database Storage Option
18.2.1.2 Compressed Data Format
18.2.1.3 Faster Rendering Engine

SECTION 19: CODE STRUCTURE REFERENCE

19.1 Main Class: CompleteAttentionMapper
19.1.1 Initialization Method (init)
19.1.1.1 Window Setup
19.1.1.2 State Variables
19.1.1.3 Data Structures
19.1.1.4 Color Definitions
19.1.1.5 UI Creation
19.1.1.6 Data Loading
19.1.1.7 Monitoring Start

SECTION 20: VERSION INFORMATION

20.1 Current Version: 4.0
20.1.1 Release Date: March 2026
20.1.2 Key Features
20.1.2.1 Complete Visual Analytics Suite
20.1.2.2 Multi-Tab Detailed Visualizations
20.1.2.3 Real-Time Heatmap with Color Gradients
20.1.2.4 Live Timeline with Event Tracking
20.1.2.5 Session History Management
20.1.2.6 Cross-Platform Support

20.2 Version History
20.2.1 Version 3.0
20.2.1.1 Added Live Visualizations
20.2.1.2 Improved Window Tracking
20.2.1.3 Focus Score Algorithm

====================================================================================================

CONCLUSION

====================================================================================================

The Offline Human Attention Mapping Tool represents a sophisticated approach to understanding human-computer interaction patterns without compromising privacy. By focusing purely on interaction signals rather than content, it provides valuable insights into attention distribution and fragmentation while maintaining complete user privacy and control.

Key achievements:

· ✅ Fully offline operation
· ✅ Privacy-first design
· ✅ Rich visual analytics
· ✅ Cross-platform compatibility
· ✅ Real-time feedback
· ✅ Historical data analysis
· ✅ No productivity judgment
· ✅ User-controlled data

This tool serves as a foundation for anyone interested in understanding their attention patterns, from students optimizing study sessions to researchers studying human-computer interaction. Its extensible architecture allows for future enhancements while maintaining its core privacy-focused philosophy.

